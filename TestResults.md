# 🧪 Test Results

_Last updated: 2025-03-31 04:53:57 UTC_



============================= test session starts ==============================
platform darwin -- Python 3.13.2, pytest-8.3.5, pluggy-1.5.0
rootdir: /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip
plugins: cov-6.0.0, asyncio-0.26.0
asyncio: mode=Mode.STRICT, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 15 items

src/tests/test_event_dispatcher.py ....F                                 [ 33%]
src/tests/test_option.py ....                                            [ 60%]
src/tests/test_poller.py .                                               [ 66%]
src/tests/test_result.py ..F..                                           [100%]

=================================== FAILURES ===================================
_______________________ test_dispatch_handles_exception ________________________

caplog = <_pytest.logging.LogCaptureFixture object at 0x103fbf4d0>

    @pytest.mark.asyncio
    async def test_dispatch_handles_exception(caplog):
        dispatcher = EventDispatcher()
    
        async def faulty_handler(event):
            raise RuntimeError("Oops!")
    
        dispatcher.register("ErrorEvent", faulty_handler)
        await dispatcher.dispatch("ErrorEvent", {})
        await asyncio.sleep(0.1)
    
>       assert "エラー発生" in caplog.text
E       assert 'エラー発生' in 'ERROR    asyncio:base_events.py:1871 Task exception was never retrieved\nfuture: <Task finished name=\'Task-14\' coro...rc/tests/test_event_dispatcher.py", line 61, in faulty_handler\n    raise RuntimeError("Oops!")\nRuntimeError: Oops!\n'
E        +  where 'ERROR    asyncio:base_events.py:1871 Task exception was never retrieved\nfuture: <Task finished name=\'Task-14\' coro...rc/tests/test_event_dispatcher.py", line 61, in faulty_handler\n    raise RuntimeError("Oops!")\nRuntimeError: Oops!\n' = <_pytest.logging.LogCaptureFixture object at 0x103fbf4d0>.text

src/tests/test_event_dispatcher.py:67: AssertionError
------------------------------ Captured log call -------------------------------
ERROR    asyncio:base_events.py:1871 Task exception was never retrieved
future: <Task finished name='Task-14' coro=<test_dispatch_handles_exception.<locals>.faulty_handler() done, defined at /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip/src/tests/test_event_dispatcher.py:60> exception=RuntimeError('Oops!')>
Traceback (most recent call last):
  File "/Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip/src/tests/test_event_dispatcher.py", line 61, in faulty_handler
    raise RuntimeError("Oops!")
RuntimeError: Oops!
____________________________ test_unwrap_err_raises ____________________________

    def test_unwrap_err_raises():
        result = Err("nope")
        try:
>           result.unwrap()

src/tests/test_result.py:19: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

self = <utils.result.Result object at 0x103fdca50>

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
>           assert str(e) == "ValueError: Called unwrap on Err: nope"
E           AssertionError: assert 'Called unwrap on Err: nope' == 'ValueError: ... on Err: nope'
E             
E             - ValueError: Called unwrap on Err: nope
E             ? ------------
E             + Called unwrap on Err: nope

src/tests/test_result.py:22: AssertionError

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

=========================== short test summary info ============================
FAILED src/tests/test_event_dispatcher.py::test_dispatch_handles_exception - assert 'エラー発生' in 'ERROR    asyncio:base_events.py:1871 Task exception was never retrieved\nfuture: <Task finished name=\'Task-14\' coro...rc/tests/test_event_dispatcher.py", line 61, in faulty_handler\n    raise RuntimeError("Oops!")\nRuntimeError: Oops!\n'
 +  where 'ERROR    asyncio:base_events.py:1871 Task exception was never retrieved\nfuture: <Task finished name=\'Task-14\' coro...rc/tests/test_event_dispatcher.py", line 61, in faulty_handler\n    raise RuntimeError("Oops!")\nRuntimeError: Oops!\n' = <_pytest.logging.LogCaptureFixture object at 0x103fbf4d0>.text
FAILED src/tests/test_result.py::test_unwrap_err_raises - AssertionError: assert 'Called unwrap on Err: nope' == 'ValueError: ... on Err: nope'
  
  - ValueError: Called unwrap on Err: nope
  ? ------------
  + Called unwrap on Err: nope
========================= 2 failed, 13 passed in 2.01s =========================
