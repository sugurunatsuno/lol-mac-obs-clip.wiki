# 🧪 Test Results

_Last updated: 2025-03-31 04:59:17 UTC_



============================= test session starts ==============================
platform darwin -- Python 3.13.2, pytest-8.3.5, pluggy-1.5.0
rootdir: /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip
plugins: cov-6.0.0, asyncio-0.26.0
asyncio: mode=Mode.STRICT, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 15 items

src/tests/test_event_dispatcher.py .....                                 [ 33%]
src/tests/test_option.py ....                                            [ 60%]
src/tests/test_poller.py .                                               [ 66%]
src/tests/test_result.py .....                                           [100%]

---------- coverage: platform darwin, python 3.13.2-final-0 ----------
Name                                 Stmts   Miss  Cover
--------------------------------------------------------
src/lol_api/__init__.py                  0      0   100%
src/lol_api/events.py                   87     40    54%
src/tests/__init__.py                    0      0   100%
src/tests/test_event_dispatcher.py      46      0   100%
src/tests/test_option.py                20      1    95%
src/tests/test_poller.py                22      0   100%
src/tests/test_result.py                23      1    96%
src/utils/__init__.py                    0      0   100%
src/utils/event_dispatcher.py           21      2    90%
src/utils/event_types.py                16      0   100%
src/utils/logger.py                     14      0   100%
src/utils/option.py                     19      0   100%
src/utils/result.py                     25      3    88%
--------------------------------------------------------
TOTAL                                  293     47    84%


============================== 15 passed in 1.98s ==============================
