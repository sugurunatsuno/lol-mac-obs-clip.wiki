# 🧪 Test Results

_Last updated: 2025-03-31 04:40:25 UTC_

```
E             
E             - Tried to unwrap an Err value
E             + Called unwrap on Err: nope

src/tests/test_result.py:22: AssertionError

---------- coverage: platform darwin, python 3.13.2-final-0 ----------
Name                            Stmts   Miss  Cover
---------------------------------------------------
src/lol_api/__init__.py             0      0   100%
src/lol_api/events.py              87     40    54%
src/tests/__init__.py               0      0   100%
src/tests/test_option.py           20      1    95%
src/tests/test_poller.py           22      0   100%
src/tests/test_result.py           23      1    96%
src/utils/__init__.py               0      0   100%
src/utils/event_dispatcher.py      21     12    43%
src/utils/event_types.py           16      0   100%
src/utils/logger.py                14      0   100%
src/utils/option.py                19      0   100%
src/utils/result.py                25      3    88%
---------------------------------------------------
TOTAL                             247     57    77%

=========================== short test summary info ============================
FAILED src/tests/test_result.py::test_unwrap_err_raises - AssertionError: assert 'Called unwrap on Err: nope' == 'Tried to unwrap an Err value'
  
  - Tried to unwrap an Err value
  + Called unwrap on Err: nope
========================= 1 failed, 9 passed in 1.67s ==========================
```
