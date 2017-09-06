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

# Enumeration Nodes per Second

```C++
#include <fplll/fplll.h>
#include <assert.h>

using namespace fplll;

// g++ -O3 `pkg-config fplll --libs` -I$VIRTUAL_ENV/include  mdc.cpp -o mdc

int main(int argc, char *argv[])
{
  assert(argc == 2);
  long d = atol(argv[1]);

  // 1. create a random matrix
  ZZ_mat<mpz_t> A;
  A.resize(d, d);
  A.gen_qary(d/2, 30);

  // 2. LLL reduce it
  lll_reduction(A, LLL_DEF_DELTA, LLL_DEF_ETA);

  // 3. GSO object
  ZZ_mat<mpz_t> U;
  ZZ_mat<mpz_t> UT;
  MatGSO<Z_NR<mpz_t>, FP_NR<double>> M(A, U, UT, 0);
  M.update_gso();

  // 4. find pruning coefficients
  FP_NR<double> radius;
  M.get_r(radius, 0, 0);
  radius *= .999;

  vector<double> r;
  for(long i = 0; i<d; ++i)
  {
    FP_NR<double> tmp;
    M.get_r(tmp, i, i);
    r.push_back(tmp.get_d());
  }

  PruningParams pr;
  prune<FP_NR<double>>(pr, radius.get_d(), pow(2.0, 50.0), r, 0.2);

  // 5. enumerate
  FastEvaluator<FP_NR<double>> evaluator(1, EVALSTRATEGY_BEST_N_SOLUTIONS, true);
  Enumeration<Z_NR<mpz_t>, FP_NR<double>> en(M, evaluator);

  int t = cputime();
  en.enumerate(0, d, radius, 0, vector<FP_NR<double>>(), vector<double>(), pr.coefficients);
  t = cputime() - t;
  uint64_t cost = en.get_nodes();

  // 6. print
  printf("dim: %3ld time: %8.3fs, nodes: %10lu, nodes/sec: %10.1f\n", d, t/1000.0, cost, 1000*(double)cost/(double)t);

  return 0;
}
```