make sure sys c path is set
```
export SYSTEMC_LIBDIR=/opt/homebrew/opt/systemc@2.3.4/lib
export SCV_ROOT=/Users/nevena.vasilievska/tools/scv-2.0.1

```

use this to make

```
make SHELL=/bin/zsh VERILATOR_ROOT="$VERILATOR_ROOT" SYSTEMC_HOME="/opt/homebrew/opt/systemc@2.3.4" SYSTEMC_LIBDIR="/opt/homebrew/opt/systemc@2.3.4/lib" SCV_ROOT="/Users/nevena.vasilievska/tools/scv-2.0.1" LDFLAGS="-L/opt/homebrew/opt/systemc@2.3.4/lib -L/Users/nevena.vasilievska/tools/scv-2.0.1/lib-macosx64 -Wl,-rpath,/opt/homebrew/opt/systemc@2.3.4/lib -Wl,-rpath,/Users/nevena.vasilievska/tools/scv-2.0.1/lib-macosx64" CPPFLAGS="-DCONF_HPDCACHE_PA_WIDTH=56 -I$VERILATOR_ROOT/../share/verilator/include -I$VERILATOR_ROOT/../share/verilator/include/vltstd -I/opt/homebrew/opt/systemc@2.3.4/include -I/Users/nevena.vasilievska/tools/scv-2.0.1/include -I$(brew --prefix systemc@2.3.4)/include -I/Users/nevena.vasilievska/Documents/uni/cva6/core/cache_subsystem/hpdcache/rtl/tb/sc_verif_lib/modules/mem_model/include -I/Users/nevena.vasilievska/Documents/uni/cva6/core/cache_subsystem/hpdcache/rtl/tb/sc_verif_lib/modules/generic_cache/include -I/Users/nevena.vasilievska/Documents/uni/cva6/core/cache_subsystem/hpdcache/rtl/tb -I/Users/nevena.vasilievska/Documents/uni/cva6/core/cache_subsystem/hpdcache/rtl/tb/sc_verif_lib/include" CXXFLAGS="-std=gnu++17 -DVM_SC=1" LDLIBS="-lscv -lsystemc -lpthread" build -j"$(sysctl -n hw.ncpu)"
```

to run no regression checks

```
make SHELL=/bin/zsh nonregression SEQUENCE=random LOG_LEVEL=1 NTRANSACTIONS=10000 NTESTS=32  
```

