# Hướng Dẫn Test Multi-Core KMHv3 với XS-GEM5

## Phân Tích Guide Gốc

### ❌ Những Điểm KHÔNG Chính Xác trong Guide Gốc

1. **Không cần tạo file config mới** - XS-GEM5 đã có sẵn hỗ trợ multi-core trong `kmhv3.py` thông qua tham số `--num-cpus`

2. **CHI không phải optional** - Trong XS-GEM5, CHI là protocol Ruby chính, không phải "optional recommendation"

3. **File `kmhv3_multicore.py` và `kmhv3_multicore_chi.py`** - Không cần thiết vì `kmhv3.py` đã hỗ trợ multi-core

4. **Code spinlock trong guide** - Không hoạt động đúng cho bare-metal RISC-V

### ✅ Những Điểm CHÍNH XÁC

1. Cần `GCB_MULTI_CORE_RESTORER` cho checkpoint multi-core
2. Build với CHI: `scons --with-protocol=CHI`
3. Tham số `--num-cpus=N` để chỉ định số core

---

## Phương Pháp Test Multi-Core Thực Tế

### Phương Pháp 1: Bare-Metal Multi-Core (Đơn Giản Nhất)

**Ưu điểm:**
- Nhanh, ít overhead
- Dễ debug và đo hiệu năng chính xác

**Nhược điểm:**
- Không có task scheduling
- Mỗi core chạy độc lập
- Không có synchronization primitives chuẩn

```bash
# Build với CHI protocol (bắt buộc cho multi-core)
scons -j$(nproc) --gold-linker build/RISCV_CHI/gem5.opt

# Chạy 2-core với script có sẵn
export GCB_MULTI_CORE_RESTORER=/path/to/multi_core_restorer.so
export GCBV_MULTI_CORE_REF_SO=/path/to/multi_core_ref.so

./build/RISCV_CHI/gem5.opt \
    configs/example/kmhv3.py \
    --ruby --num-cpus=2 \
    --generic-rv-cpt=/path/to/checkpoint.bin \
    --maxinsts=100000000
```

**Đánh giá: 6/10** - Chỉ phù hợp cho test cache coherence cơ bản, không thể đo hiệu năng multi-threaded thực sự.

---

### Phương Pháp 2: RTOS (FreeRTOS, RT-Thread) - **KHUYẾN NGHỊ**

**Ưu điểm:**
- Task scheduling thực sự
- Synchronization primitives (mutex, semaphore, queue)
- Có thể chạy benchmark theo chuẩn (CoreMark-Pro multicore)
- Lightweight, boot nhanh trong GEM5

**Nhược điểm:**
- Cần port RTOS cho Xiangshan/RISC-V
- Không có full memory protection như Linux

```
┌─────────────────────────────────────────────────┐
│                    RTOS                          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐          │
│  │ Task 0  │  │ Task 1  │  │ Task 2  │  ...     │
│  └────┬────┘  └────┬────┘  └────┬────┘          │
│       │            │            │                │
│  ┌────▼────────────▼────────────▼────┐          │
│  │         RTOS Scheduler            │          │
│  └────┬─────────────┬────────────────┘          │
└───────┼─────────────┼────────────────────────────┘
        │             │
   ┌────▼────┐   ┌────▼────┐
   │  Core 0 │   │  Core 1 │
   └─────────┘   └─────────┘
```

#### Cách Thực Hiện với RTOS

**Bước 1: Chuẩn bị RTOS image**

Có thể dùng:
- **FreeRTOS** - Nhẹ, dễ port
- **RT-Thread** - Có sẵn RISC-V support tốt
- **Zephyr RTOS** - Support multi-core RISC-V

```bash
# Ví dụ với RT-Thread
git clone https://github.com/RT-Thread/rt-thread
cd rt-thread/bsp/qemu-virt64-riscv

# Cấu hình SMP
menuconfig
# Enable: RT_USING_SMP, RT_CPUS_NR=4

# Build
scons
```

**Bước 2: Chạy trong GEM5**

```bash
./build/RISCV_CHI/gem5.opt \
    configs/example/kmhv3.py \
    --ruby --num-cpus=4 \
    --raw-cpt \
    --generic-rv-cpt=/path/to/rtthread.bin \
    --maxinsts=1000000000
```

**Đánh giá: 8/10** - Phù hợp nhất cho đo hiệu năng multi-core với task management thực sự.

---

### Phương Pháp 3: Linux Full System

**Ưu điểm:**
- Hoàn chỉnh nhất
- Có thể chạy SPEC, Parsec, và các benchmark chuẩn
- Process scheduling, memory management đầy đủ
- Có thể dùng perf, ftrace để profiling

**Nhược điểm:**
- Boot chậm (hàng giờ trong GEM5)
- Overhead cao
- Cần kernel config đúng cho SMP

**Đánh giá: 7/10** - Chính xác nhất nhưng rất chậm, thường dùng checkpoint.

---

## So Sánh Các Phương Pháp

| Tiêu Chí | Bare-Metal | RTOS | Linux |
|----------|------------|------|-------|
| **Thời gian boot** | Tức thì | < 1 phút | Hàng giờ |
| **Task Scheduling** | ❌ Không | ✅ Có | ✅ Có |
| **Đo hiệu năng chuẩn** | ⚠️ Hạn chế | ✅ Tốt | ✅ Tốt nhất |
| **Độ phức tạp** | Thấp | Trung bình | Cao |
| **Multi-thread primitives** | ❌ Manual | ✅ Mutex/Sem | ✅ Pthread |
| **Benchmark support** | CoreMark basic | CoreMark-Pro | SPEC, Parsec |

---

## Benchmark Chuẩn Cho Multi-Core

### 1. CoreMark-Pro (Multicore)

```c
// CoreMark-Pro có multi-threaded workloads:
// - zip-test (parallel compression)
// - sha-test (parallel hashing)
// - parser-125 (XML parsing)
// Cần RTOS hoặc Linux để chạy
```

### 2. EEMBC MultiBench

- Benchmark chuyên cho embedded multi-core
- Hỗ trợ bare-metal với custom scheduler

### 3. PARSEC (Linux)

```bash
# Các workload parallel phổ biến:
# - blackscholes (financial)
# - bodytrack (computer vision)
# - fluidanimate (physics)
# Yêu cầu Linux full system
```

---

## Khuyến Nghị Thực Tế

### Nếu mục tiêu là **test cache coherence và CHI protocol**:
→ Dùng **bare-metal** với memory stress test

```bash
# XS-GEM5 đã có ruby_mem_test.py
./build/RISCV_CHI/gem5.opt \
    configs/example/ruby_mem_test.py \
    --num-cpus=4 --ruby
```

### Nếu mục tiêu là **đo hiệu năng multi-core theo chuẩn**:
→ Dùng **RTOS** với CoreMark-Pro

```
Workflow:
1. Port FreeRTOS/RT-Thread cho XS-GEM5
2. Integrate CoreMark-Pro
3. Compile SMP binary
4. Chạy với --num-cpus=N
5. Thu thập stats từ m5out/
```

### Nếu mục tiêu là **mô phỏng workload thực tế**:
→ Dùng **Linux với checkpoint**

```bash
# Sử dụng SPEC checkpoint có sẵn
./build/RISCV_CHI/gem5.opt \
    configs/example/kmhv3.py \
    --ruby --num-cpus=4 \
    --generic-rv-cpt=/path/to/spec_multithread_checkpoint.gcpt
```

---

## Cấu Trúc Test Hiệu Năng Chuẩn

```
┌─────────────────────────────────────────────────────────────┐
│                    Performance Metrics                       │
├─────────────────────────────────────────────────────────────┤
│  1. Throughput: Instructions/second across all cores        │
│  2. Speedup: T_1core / T_Ncore                              │
│  3. Efficiency: Speedup / N_cores                           │
│  4. Cache Miss Rate: Per-core và shared L3                  │
│  5. Memory Bandwidth Utilization                            │
│  6. Inter-core Communication Latency (CHI protocol)         │
└─────────────────────────────────────────────────────────────┘
```

### Script Thu Thập Stats

```bash
#!/bin/bash
# collect_multicore_stats.sh

STATS_FILE="m5out/stats.txt"

echo "=== Multi-Core Performance Analysis ==="

# Per-core IPC
for i in 0 1 2 3; do
    grep "system.cpu$i.ipc" $STATS_FILE
done

# Cache stats
grep "system.ruby.L1Cache" $STATS_FILE | grep -E "hits|misses"
grep "system.ruby.L2Cache" $STATS_FILE | grep -E "hits|misses"
grep "system.ruby.L3Cache" $STATS_FILE | grep -E "hits|misses"

# Memory bandwidth
grep "system.mem_ctrl" $STATS_FILE | grep -E "bytesRead|bytesWritten"

# CHI protocol stats
grep "system.ruby.network" $STATS_FILE | grep -E "flits|latency"
```

---

## Kết Luận

1. **Guide gốc có nhiều điểm không chính xác** - Không cần tạo config mới, XS-GEM5 đã hỗ trợ sẵn

2. **Phương pháp tốt nhất cho đo hiệu năng chuẩn**: RTOS (FreeRTOS/RT-Thread)
   - Có task scheduling thực sự
   - Nhẹ và nhanh
   - Hỗ trợ benchmark multicore chuẩn

3. **Lệnh đúng để test multi-core trong XS-GEM5**:
   ```bash
   ./build/RISCV_CHI/gem5.opt \
       configs/example/kmhv3.py \
       --ruby --num-cpus=4 \
       --generic-rv-cpt=/path/to/binary.bin
   ```

4. **Cần chuẩn bị**:
   - Multi-core restorer: `GCB_MULTI_CORE_RESTORER`
   - Multi-core ref SO: `GCBV_MULTI_CORE_REF_SO`
   - Build với CHI: `build/RISCV_CHI/gem5.opt`
