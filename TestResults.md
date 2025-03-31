# 🧪 Test Results

_Last updated: 2025-03-31 04:42:32 UTC_



============================= test session starts ==============================
platform darwin -- Python 3.13.2, pytest-8.3.5, pluggy-1.5.0
rootdir: /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip
plugins: cov-6.0.0, asyncio-0.26.0
asyncio: mode=Mode.STRICT, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 10 items

src/tests/test_option.py ....                                            [ 40%]
src/tests/test_poller.py .                                               [ 50%]
src/tests/test_result.py ..F..                                           [100%]

=================================== FAILURES ===================================
____________________________ test_unwrap_err_raises ____________________________

    def test_unwrap_err_raises():
        result = Err("nope")
        try:
>           result.unwrap()

src/tests/test_result.py:19: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

self = <utils.result.Result object at 0x104cc4690>

    def unwrap(self) -> T:
        """
        Okの値を取り出します。Errの場合は例外を投げます。
    
        Returns:
            T: Okの値。
    
        Raises:
            ValueError: Errだった場合。
        """
        if not self._is_ok:
>           raise ValueError(f"Called unwrap on Err: {self._value}")
E           ValueError: Called unwrap on Err: nope

src/utils/result.py:47: ValueError

During handling of the above exception, another exception occurred:

    def test_unwrap_err_raises():
        result = Err("nope")
        try:
            result.unwrap()
            assert False, "Expected ValueError"
        except ValueError as e:
>           assert str(e) == "Tried to unwrap an Err value"
E           AssertionError: assert 'Called unwrap on Err: nope' == 'Tried to unwrap an Err value'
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
========================= 1 failed, 9 passed in 1.62s ==========================
