# Perf

[Perf](http://www.brendangregg.com/perf.html) uses Linux performance counters.

```sh
make clean
CXXFLAGS="-O2 -ggdb -fno-omit-frame-pointer" ./configure --prefix=$VIRTUAL_ENV --disable-static
make -j4 install
latticegen n 90 30 b > lattice.txt
perf record -F 10000 ./fplll/fplll -a lll -f double -m fast < lattice.txt -v  > /dev/null
perf report
perf annotate --stdio
```