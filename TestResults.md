# 🧪 Test Results

_Last updated: 2025-03-31 13:29:50 UTC_

```
============================= test session starts ==============================
platform darwin -- Python 3.13.2, pytest-8.3.5, pluggy-1.5.0
rootdir: /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip
plugins: cov-6.0.0, asyncio-0.26.0
asyncio: mode=Mode.STRICT, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 30 items

src/tests/test_config.py ....                                            [ 13%]
src/tests/test_dump.py ..                                                [ 20%]
src/tests/test_event_dispatcher.py .....                                 [ 36%]
src/tests/test_main.py ..                                                [ 43%]
src/tests/test_obs_client.py F.FF                                        [ 56%]
src/tests/test_option.py ....                                            [ 70%]
src/tests/test_player.py ..F                                             [ 80%]
src/tests/test_poller.py .                                               [ 83%]
src/tests/test_result.py .....                                           [100%]

=================================== FAILURES ===================================
_______________________ test_get_obs_connection_success ________________________

    @pytest.mark.asyncio
    async def test_get_obs_connection_success():
        fake_ws = AsyncMock()
        fake_ws.open = True
    
        async def mock_recv():
            return '{"op":2,"d":{"rpcVersion":1}}'
    
        fake_ws.recv = mock_recv
    
        with patch("obs.obs_client.websockets.connect", return_value=fake_ws):
            result = await get_obs_connection()
    
>       assert result.is_ok()
E       assert False
E        +  where False = is_ok()
E        +    where is_ok = <utils.result.Result object at 0x101667380>.is_ok

src/tests/test_obs_client.py:20: AssertionError
----------------------------- Captured stdout call -----------------------------
[E] ❌ OBS接続またはIdentifyエラー: object AsyncMock can't be used in 'await' expression
------------------------------ Captured log call -------------------------------
ERROR    lol-replay:obs_client.py:35 ❌ OBS接続またはIdentifyエラー: object AsyncMock can't be used in 'await' expression
______________________ test_trigger_replay_buffer_success ______________________

    @pytest.mark.asyncio
    async def test_trigger_replay_buffer_success():
        fake_ws = AsyncMock()
        fake_ws.open = True
        fake_ws.recv = AsyncMock(side_effect=[
            '{"op":2,"d":{"rpcVersion":1}}',  # Identify response
            '{"op":7,"d":{"requestId":"saveReplay","requestType":"SaveReplayBuffer"}}'  # SaveReplayBuffer response
        ])
    
        with patch("obs.obs_client.websockets.connect", return_value=fake_ws):
            result = await trigger_replay_buffer()
    
>       assert result.is_ok()
E       assert False
E        +  where False = is_ok()
E        +    where is_ok = <utils.result.Result object at 0x102abe060>.is_ok

src/tests/test_obs_client.py:44: AssertionError
----------------------------- Captured stdout call -----------------------------
[E] ❌ OBS接続またはIdentifyエラー: object AsyncMock can't be used in 'await' expression
------------------------------ Captured log call -------------------------------
ERROR    lol-replay:obs_client.py:35 ❌ OBS接続またはIdentifyエラー: object AsyncMock can't be used in 'await' expression
______________________ test_trigger_replay_buffer_failure ______________________

    @pytest.mark.asyncio
    async def test_trigger_replay_buffer_failure():
        fake_ws = AsyncMock()
        fake_ws.open = True
        fake_ws.recv = AsyncMock(side_effect=Exception("Send failed"))
    
        with patch("obs.obs_client.websockets.connect", return_value=fake_ws):
            result = await trigger_replay_buffer()
    
        assert result.is_err()
>       assert "Send failed" in result.unwrap_err()
E       assert 'Send failed' in "object AsyncMock can't be used in 'await' expression"
E        +  where "object AsyncMock can't be used in 'await' expression" = unwrap_err()
E        +    where unwrap_err = <utils.result.Result object at 0x102ae8830>.unwrap_err

src/tests/test_obs_client.py:60: AssertionError
----------------------------- Captured stdout call -----------------------------
[E] ❌ OBS接続またはIdentifyエラー: object AsyncMock can't be used in 'await' expression
------------------------------ Captured log call -------------------------------
ERROR    lol-replay:obs_client.py:35 ❌ OBS接続またはIdentifyエラー: object AsyncMock can't be used in 'await' expression
___________________ test_get_active_player_name_api_failure ____________________

mock_get = <MagicMock name='get' id='4341209408'>

    @patch("lol_api.player.requests.get", side_effect=Exception("No connection"))
    def test_get_active_player_name_api_failure(mock_get):
        # API失敗
        _active_player_cache._value = None
        _active_player_timestamp._value = None
    
        result = get_active_player_name()
>       assert result.is_none()
E       assert False
E        +  where False = is_none()
E        +    where is_none = <utils.option.Option object at 0x102c37930>.is_none

src/tests/test_player.py:42: AssertionError
=============================== warnings summary ===============================
src/obs/obs_client.py:10
  /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip/src/obs/obs_client.py:10: DeprecationWarning: websockets.WebSocketClientProtocol is deprecated
    obs_ws: Option[websockets.WebSocketClientProtocol] = None_()

.venv/lib/python3.13/site-packages/websockets/legacy/__init__.py:6
  /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip/.venv/lib/python3.13/site-packages/websockets/legacy/__init__.py:6: DeprecationWarning: websockets.legacy is deprecated; see https://websockets.readthedocs.io/en/stable/howto/upgrade.html for upgrade instructions
    warnings.warn(  # deprecated in 14.0 - 2024-11-09

src/obs/obs_client.py:13
  /Users/suguru/Runner/actions-runner/_work/lol-mac-obs-clip/lol-mac-obs-clip/src/obs/obs_client.py:13: DeprecationWarning: websockets.WebSocketClientProtocol is deprecated
    async def get_obs_connection() -> Result[websockets.WebSocketClientProtocol, str]:

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html

---------- coverage: platform darwin, python 3.13.2-final-0 ----------
Name                                 Stmts   Miss  Cover
--------------------------------------------------------
src/dump.py                             70     28    60%
src/lol_api/__init__.py                  0      0   100%
src/lol_api/events.py                   51     10    80%
src/lol_api/player.py                   23      3    87%
src/main.py                             53     25    53%
src/obs/__init__.py                      0      0   100%
src/obs/obs_client.py                   37     17    54%
src/tests/__init__.py                    0      0   100%
src/tests/test_config.py                26      0   100%
src/tests/test_dump.py                  45      0   100%
src/tests/test_event_dispatcher.py      46      0   100%
src/tests/test_main.py                  19      0   100%
src/tests/test_obs_client.py            39      3    92%
src/tests/test_option.py                20      1    95%
src/tests/test_player.py                30      0   100%
src/tests/test_poller.py                22      0   100%
src/tests/test_result.py                23      1    96%
src/utils/__init__.py                    0      0   100%
src/utils/config.py                     24      2    92%
src/utils/event_dispatcher.py           21      2    90%
src/utils/event_types.py                16      0   100%
src/utils/logger.py                     14      0   100%
src/utils/option.py                     19      0   100%
src/utils/result.py                     25      1    96%
--------------------------------------------------------
TOTAL                                  623     93    85%

=========================== short test summary info ============================
FAILED src/tests/test_obs_client.py::test_get_obs_connection_success - assert False
 +  where False = is_ok()
 +    where is_ok = <utils.result.Result object at 0x101667380>.is_ok
FAILED src/tests/test_obs_client.py::test_trigger_replay_buffer_success - assert False
 +  where False = is_ok()
 +    where is_ok = <utils.result.Result object at 0x102abe060>.is_ok
FAILED src/tests/test_obs_client.py::test_trigger_replay_buffer_failure - assert 'Send failed' in "object AsyncMock can't be used in 'await' expression"
 +  where "object AsyncMock can't be used in 'await' expression" = unwrap_err()
 +    where unwrap_err = <utils.result.Result object at 0x102ae8830>.unwrap_err
FAILED src/tests/test_player.py::test_get_active_player_name_api_failure - assert False
 +  where False = is_none()
 +    where is_none = <utils.option.Option object at 0x102c37930>.is_none
=================== 4 failed, 26 passed, 3 warnings in 2.36s ===================
```