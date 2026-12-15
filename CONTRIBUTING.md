# Contributing to Unshroud

Bug reports, test cases and pull requests are welcome.

## Reporting a bug

Open an issue with:

- what you ran: the tool, the full command line, and the PE image if you can share it (otherwise its SHA-256 and
  where it came from);
- the RVA of the function and the number of arguments you gave;
- what Unshroud printed, and what you expected instead;
- your CPU and Windows version, since flags that the manual leaves undefined follow the host CPU.

A wrong result (a simplified expression that is not equal to the input, a branch called dead that a native run
takes, an output resolved to the wrong value) matters more than a missing one. Please say which kind you found.

Security problems go through [SECURITY.md](SECURITY.md), not public issues.

## Pull requests

1. Build with `build.bat` (see the README for what it needs).
2. Run the whole test suite and include its last lines in the pull request:

   ```sh
   ./test.sh          # must end with "0 failed"
   ```

   The exception and trap checks need the Python module `build\unshroud.pyd`. `gen_ninja.py` builds it when the
   Python running the build has its headers and import library; otherwise set `UNSHROUD_PYTHON` or
   `UNSHROUD_PYLIB`.
3. Keep one change per pull request, and say how you checked it.

What a change has to keep:

- **Instruction semantics**: `t_diff` reports 0 forms that differ from the CPU and 0 symbolic inconsistencies.
- **Simplifier and resolver**: `t_simp` and `t_mod` report 0 wrong; for changes that affect MBA results, the GAMBA
  scores from `bench/gamba/rescore.py` are no worse, with no wrong result.
- **Exploration**: the four suites still reach every path and resolve every output with `wrong 0`.

Code is C++20 built with clang-cl; follow the style of the code around your change.

## License

Unshroud is licensed under the GNU General Public License version 3 only. By sending a contribution you agree that it
is licensed under the same terms. The attribution in `NOTICE` stays in every copy and derived work.
