# KMHv3.py Dependency Analysis

## Entry Point
`configs/example/kmhv3.py`

## Complete Dependency Tree

```
configs/example/kmhv3.py                         <- ENTRY POINT
|
+-- [stdlib] argparse, sys
+-- [gem5-core] m5, m5.defines, m5.objects.*, m5.util, m5.util.fdthelper
|
+-- configs/ruby/Ruby.py                          <- Ruby memory system
|   +-- gem5.isas, gem5.runtime
|   +-- configs/common/FileSystemConfig.py        <- Pseudo filesystem setup
|   +-- configs/common/MemConfig.py               <- (shared)
|   +-- configs/common/ObjectList.py              <- (shared)
|   +-- configs/network/Network.py                <- Network topology creation
|   +-- configs/topologies/*.py                   <- Topology implementations
|       +-- BaseTopology.py, Crossbar.py (default)
|       +-- Mesh_XY.py, Mesh_westfirst.py
|       +-- MeshDirCorners_XY.py, CustomMesh.py
|       +-- CrossbarGarnet.py, Pt2Pt.py, Cluster.py
|
+-- configs/common/FSConfig.py                    <- Full-system configuration
|   +-- configs/common/Benchmarks.py
|   +-- configs/common/ObjectList.py
|   +-- configs/common/Caches.py
|
+-- configs/common/SysPaths.py                    <- File path resolution
|
+-- configs/common/Benchmarks.py                  <- Benchmark configurations
|   +-- configs/common/SysPaths.py
|
+-- configs/common/Simulation.py                  <- Simulation control
|   +-- configs/common/CpuConfig.py
|   +-- configs/common/ObjectList.py
|
+-- configs/common/Caches.py                      <- Cache class definitions
|
+-- configs/common/xiangshan.py                   <- CORE: Xiangshan system builder
    +-- configs/ruby/Ruby.py
    +-- configs/common/FSConfig.py
    +-- configs/common/SysPaths.py
    +-- configs/common/Benchmarks.py
    +-- configs/common/Simulation.py
    +-- configs/common/CacheConfig.py             <- Cache hierarchy configuration
    |   +-- configs/common/Caches.py
    |   +-- configs/common/ObjectList.py
    |   +-- configs/common/PrefetcherConfig.py    <- Prefetcher creation
    |       +-- m5.objects.Prefetcher (XSPhysicalSmallBOP, XSVirtualLargeBOP)
    |       +-- configs/common/Caches.py
    |       +-- configs/common/ObjectList.py
    +-- configs/common/CpuConfig.py
    +-- configs/common/MemConfig.py               <- Memory controller configuration
    |   +-- configs/common/ObjectList.py
    |   +-- configs/common/HMC.py                 <- Hybrid Memory Cube config
    +-- configs/common/ObjectList.py
    +-- configs/common/Caches.py
    +-- configs/common/Options.py                 <- Command-line argument definitions
    |   +-- configs/common/Benchmarks.py
    |   +-- configs/common/ObjectList.py
    +-- configs/common/FUScheduler.py             <- Functional Unit & Scheduler defs
        +-- m5.SimObject, m5.params
        +-- m5.objects.FuncUnit, FuncUnitConfig, FuncScheduler
```

## Execution Flow

```
kmhv3.py::__m5_main__
  |
  +-- 1. xiangshan_system_init()                 [xiangshan.py:493]
  |     +-- Options.addCommonOptions(parser)
  |     +-- Options.addXiangshanFSOptions(parser)
  |     +-- Ruby.define_options(parser)            (if --ruby)
  |     +-- Simulation.setMemClass(args)
  |
  +-- 2. build_xiangshan_system(args)             [xiangshan.py:198]
  |     +-- makeBareMetalXiangshanSystem()         [FSConfig.py:660]
  |     +-- config_xiangshan_inputs()              [xiangshan.py:73]
  |     +-- CacheConfig.config_cache()             [CacheConfig.py:194]
  |     |     +-- config_classic_l2() or config_aligned_l2()
  |     |     +-- PrefetcherConfig.create_prefetcher()
  |     +-- MemConfig.config_mem()                 [MemConfig.py:110]
  |     +-- config_difftest()                      [xiangshan.py:182]
  |
  +-- 3. setKmhV3Params(args, test_sys)           [kmhv3.py:22]
  |     +-- KMHV3Scheduler()                       [FUScheduler.py:187]
  |
  +-- 4. Simulation.run_vanilla()                 [Simulation.py:774]
        +-- m5.instantiate()
        +-- benchCheckpoints() -> m5.simulate()
```

## All Files (19 custom Python files + m5.objects)

| # | File | Path | Role |
|---|------|------|------|
| 1 | kmhv3.py | configs/example/ | Entry point - KunminghuV3 config |
| 2 | xiangshan.py | configs/common/ | Core builder for Xiangshan system |
| 3 | FSConfig.py | configs/common/ | Full-system platform setup |
| 4 | Simulation.py | configs/common/ | Simulation run control |
| 5 | Options.py | configs/common/ | Command-line argument definitions |
| 6 | Caches.py | configs/common/ | L1/L2/L3 cache class definitions |
| 7 | CacheConfig.py | configs/common/ | Cache hierarchy configuration |
| 8 | PrefetcherConfig.py | configs/common/ | Prefetcher creation for cache levels |
| 9 | MemConfig.py | configs/common/ | Memory controller configuration |
| 10 | CpuConfig.py | configs/common/ | CPU class configuration |
| 11 | ObjectList.py | configs/common/ | SimObject class registry |
| 12 | FUScheduler.py | configs/common/ | Scheduler + Functional Unit definitions |
| 13 | SysPaths.py | configs/common/ | System file path resolution |
| 14 | Benchmarks.py | configs/common/ | Benchmark configurations |
| 15 | FileSystemConfig.py | configs/common/ | Pseudo filesystem (/proc, /sys) |
| 16 | HMC.py | configs/common/ | Hybrid Memory Cube config |
| 17 | Ruby.py | configs/ruby/ | Ruby coherence memory system |
| 18 | Network.py | configs/network/ | Network topology (Simple/Garnet) |
| 19 | topologies/*.py | configs/topologies/ | Topology implementations |
