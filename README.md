Last updated: 2026-12-02

# مكتبة socketio للغة APL

Socket.IO. كلمات عربية للغة APL تلف حزمة Python الحقيقية `socketio`.

## التثبيت

```
عمار مكتبة تحميل socketio
```

أو من داخل مشروعك:

```apl
استورد socketio
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `socketio`، فلازم تكون متسطبة:

```
pip install python-socketio
```

## الكلمات اللي بتضيفها

**243 عنصراً عربياً** (الدوال: 232، الثوابت: 11).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير` | `socketio.base_server.BaseServer` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_ترانسبورت` | `socketio.base_server.BaseServer.transport` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_جلب_ينفيرون` | `socketio.base_server.BaseServer.get_environ` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_رومس` | `socketio.base_server.BaseServer.rooms` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_ريجيستير_ناميسباك` | `socketio.base_server.BaseServer.register_namespace` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_عند` | `socketio.base_server.BaseServer.on` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_هل_اسينسيو_باسيد` | `socketio.base_server.BaseServer.is_asyncio_based` | دالة |
| `سوكت_آي_أو_أساس_سيرفير_أساس_سيرفير_يفينت` | `socketio.base_server.BaseServer.event` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت` | `socketio.base_client.BaseClient` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت_ترانسبورت` | `socketio.base_client.BaseClient.transport` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت_جلب_سيد` | `socketio.base_client.BaseClient.get_sid` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت_ريجيستير_ناميسباك` | `socketio.base_client.BaseClient.register_namespace` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت_عند` | `socketio.base_client.BaseClient.on` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت_هل_اسينسيو_باسيد` | `socketio.base_client.BaseClient.is_asyncio_based` | دالة |
| `سوكت_آي_أو_أساس_كلينت_أساس_كلينت_يفينت` | `socketio.base_client.BaseClient.event` | دالة |
| `سوكت_آي_أو_أساس_كلينت_سيجنال_هاندلير` | `socketio.base_client.signal_handler` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير` | `socketio.base_manager.BaseManager` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_باسيك_أغلق_روم` | `socketio.base_manager.BaseManager.basic_close_room` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_باسيك_ديسكونيكت` | `socketio.base_manager.BaseManager.basic_disconnect` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_باسيك_ليف_روم` | `socketio.base_manager.BaseManager.basic_leave_room` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_باسيك_ينتير_روم` | `socketio.base_manager.BaseManager.basic_enter_room` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_بر_ديسكونيكت` | `socketio.base_manager.BaseManager.pre_disconnect` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_بر_كونيكت` | `socketio.base_manager.BaseManager.pre_connect` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_جلب_بارتيسيبانتس` | `socketio.base_manager.BaseManager.get_participants` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_جلب_رومس` | `socketio.base_manager.BaseManager.get_rooms` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_جلب_ناميسباسيس` | `socketio.base_manager.BaseManager.get_namespaces` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_سيد_فروم_يو_سيد` | `socketio.base_manager.BaseManager.sid_from_eio_sid` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_ضبط_سيرفير` | `socketio.base_manager.BaseManager.set_server` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_كونيكت` | `socketio.base_manager.BaseManager.connect` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_هل_بر_كونيكتيد` | `socketio.base_manager.BaseManager.is_pre_connected` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_هل_سيد_روم` | `socketio.base_manager.BaseManager.is_sid_room` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_هل_كونيكتيد` | `socketio.base_manager.BaseManager.is_connected` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_ينيتياليز` | `socketio.base_manager.BaseManager.initialize` | دالة |
| `سوكت_آي_أو_أساس_ماناجير_أساس_ماناجير_يو_سيد_فروم_سيد` | `socketio.base_manager.BaseManager.eio_sid_from_sid` | دالة |
| `سوكت_آي_أو_أساس_ناميسباك_أساس_سيرفير_ناميسباك` | `socketio.base_namespace.BaseServerNamespace` | دالة |
| `سوكت_آي_أو_أساس_ناميسباك_أساس_سيرفير_ناميسباك_رومس` | `socketio.base_namespace.BaseServerNamespace.rooms` | دالة |
| `سوكت_آي_أو_أساس_ناميسباك_أساس_كلينت_ناميسباك` | `socketio.base_namespace.BaseClientNamespace` | دالة |
| `سوكت_آي_أو_أساس_ناميسباك_أساس_ناميسباك` | `socketio.base_namespace.BaseNamespace` | دالة |
| `سوكت_آي_أو_أساس_ناميسباك_أساس_ناميسباك_هل_اسينسيو_باسيد` | `socketio.base_namespace.BaseNamespace.is_asyncio_based` | دالة |
| `سوكت_آي_أو_ادمين_يفينت_بوفير` | `socketio.admin.EventBuffer` | دالة |
| `سوكت_آي_أو_ادمين_يفينت_بوفير_بوش` | `socketio.admin.EventBuffer.push` | دالة |
| `سوكت_آي_أو_ادمين_يفينت_بوفير_جلب_اند_امسح` | `socketio.admin.EventBuffer.get_and_clear` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير` | `socketio.admin.InstrumentedServer` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ادمين_ديسكونيكت` | `socketio.admin.InstrumentedServer.admin_disconnect` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ادمين_كونيكت` | `socketio.admin.InstrumentedServer.admin_connect` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ادمين_ليف_روم` | `socketio.admin.InstrumentedServer.admin_leave_room` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ادمين_يميت` | `socketio.admin.InstrumentedServer.admin_emit` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ادمين_ينتير_روم` | `socketio.admin.InstrumentedServer.admin_enter_room` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_سيرياليز_سوكيت` | `socketio.admin.InstrumentedServer.serialize_socket` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_شوتدون` | `socketio.admin.InstrumentedServer.shutdown` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ونينسترومينت` | `socketio.admin.InstrumentedServer.uninstrument` | دالة |
| `سوكت_آي_أو_ادمين_ينسترومينتيد_سيرفير_ينسترومينت` | `socketio.admin.InstrumentedServer.instrument` | دالة |
| `سوكت_آي_أو_اسجي_ASGI_اب` | `socketio.asgi.ASGIApp` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير` | `socketio.async_admin.InstrumentedAsyncServer` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ادمين_ديسكونيكت` | `socketio.async_admin.InstrumentedAsyncServer.admin_disconnect` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ادمين_كونيكت` | `socketio.async_admin.InstrumentedAsyncServer.admin_connect` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ادمين_ليف_روم` | `socketio.async_admin.InstrumentedAsyncServer.admin_leave_room` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ادمين_يميت` | `socketio.async_admin.InstrumentedAsyncServer.admin_emit` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ادمين_ينتير_روم` | `socketio.async_admin.InstrumentedAsyncServer.admin_enter_room` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_سيرياليز_سوكيت` | `socketio.async_admin.InstrumentedAsyncServer.serialize_socket` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_شوتدون` | `socketio.async_admin.InstrumentedAsyncServer.shutdown` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ونينسترومينت` | `socketio.async_admin.InstrumentedAsyncServer.uninstrument` | دالة |
| `سوكت_آي_أو_اسينك_ادمين_ينسترومينتيد_اسينك_سيرفير_ينسترومينت` | `socketio.async_admin.InstrumentedAsyncServer.instrument` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير` | `socketio.async_pubsub_manager.AsyncPubSubManager` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_أغلق_روم` | `socketio.async_pubsub_manager.AsyncPubSubManager.close_room` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_ديسكونيكت` | `socketio.async_pubsub_manager.AsyncPubSubManager.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_كان_ديسكونيكت` | `socketio.async_pubsub_manager.AsyncPubSubManager.can_disconnect` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_ليف_روم` | `socketio.async_pubsub_manager.AsyncPubSubManager.leave_room` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_يميت` | `socketio.async_pubsub_manager.AsyncPubSubManager.emit` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_ينتير_روم` | `socketio.async_pubsub_manager.AsyncPubSubManager.enter_room` | دالة |
| `سوكت_آي_أو_اسينك_بوبسوب_ماناجير_اسينك_بوب_سوب_ماناجير_ينيتياليز` | `socketio.async_pubsub_manager.AsyncPubSubManager.initialize` | دالة |
| `سوكت_آي_أو_اسينك_ريديس_ماناجير_اسينك_ريديس_ماناجير` | `socketio.async_redis_manager.AsyncRedisManager` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير` | `socketio.async_server.AsyncServer` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_أغلق_روم` | `socketio.async_server.AsyncServer.close_room` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_اتاتش` | `socketio.async_server.AsyncServer.attach` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_استدعاء` | `socketio.async_server.AsyncServer.call` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_بدء_باكجراوند_تاسك` | `socketio.async_server.AsyncServer.start_background_task` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_جلب_سيسيون` | `socketio.async_server.AsyncServer.get_session` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_ديسكونيكت` | `socketio.async_server.AsyncServer.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_ساف_سيسيون` | `socketio.async_server.AsyncServer.save_session` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_سيسيون` | `socketio.async_server.AsyncServer.session` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_سيند` | `socketio.async_server.AsyncServer.send` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_شوتدون` | `socketio.async_server.AsyncServer.shutdown` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_ليف_روم` | `socketio.async_server.AsyncServer.leave_room` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_نوم` | `socketio.async_server.AsyncServer.sleep` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_هاندل_ريكويست` | `socketio.async_server.AsyncServer.handle_request` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_هل_اسينسيو_باسيد` | `socketio.async_server.AsyncServer.is_asyncio_based` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_يميت` | `socketio.async_server.AsyncServer.emit` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_ينتير_روم` | `socketio.async_server.AsyncServer.enter_room` | دالة |
| `سوكت_آي_أو_اسينك_سيرفير_اسينك_سيرفير_ينسترومينت` | `socketio.async_server.AsyncServer.instrument` | دالة |
| `سوكت_آي_أو_اسينك_سيمبل_كلينت_اسينك_سيمبل_كلينت` | `socketio.async_simple_client.AsyncSimpleClient` | دالة |
| `سوكت_آي_أو_اسينك_سيمبل_كلينت_اسينك_سيمبل_كلينت_استدعاء` | `socketio.async_simple_client.AsyncSimpleClient.call` | دالة |
| `سوكت_آي_أو_اسينك_سيمبل_كلينت_اسينك_سيمبل_كلينت_ديسكونيكت` | `socketio.async_simple_client.AsyncSimpleClient.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_سيمبل_كلينت_اسينك_سيمبل_كلينت_ريسيف` | `socketio.async_simple_client.AsyncSimpleClient.receive` | دالة |
| `سوكت_آي_أو_اسينك_سيمبل_كلينت_اسينك_سيمبل_كلينت_كونيكت` | `socketio.async_simple_client.AsyncSimpleClient.connect` | دالة |
| `سوكت_آي_أو_اسينك_سيمبل_كلينت_اسينك_سيمبل_كلينت_يميت` | `socketio.async_simple_client.AsyncSimpleClient.emit` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت` | `socketio.async_client.AsyncClient` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_استدعاء` | `socketio.async_client.AsyncClient.call` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_انتظار` | `socketio.async_client.AsyncClient.wait` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_بدء_باكجراوند_تاسك` | `socketio.async_client.AsyncClient.start_background_task` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_ديسكونيكت` | `socketio.async_client.AsyncClient.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_سيند` | `socketio.async_client.AsyncClient.send` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_شوتدون` | `socketio.async_client.AsyncClient.shutdown` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_كونيكت` | `socketio.async_client.AsyncClient.connect` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_نوم` | `socketio.async_client.AsyncClient.sleep` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_هل_اسينسيو_باسيد` | `socketio.async_client.AsyncClient.is_asyncio_based` | دالة |
| `سوكت_آي_أو_اسينك_كلينت_اسينك_كلينت_يميت` | `socketio.async_client.AsyncClient.emit` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير` | `socketio.async_manager.AsyncManager` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_أغلق_روم` | `socketio.async_manager.AsyncManager.close_room` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_بر_كونيكت` | `socketio.async_manager.AsyncManager.pre_connect` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_تريجير_رد_نداء` | `socketio.async_manager.AsyncManager.trigger_callback` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_ديسكونيكت` | `socketio.async_manager.AsyncManager.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_كان_ديسكونيكت` | `socketio.async_manager.AsyncManager.can_disconnect` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_كونيكت` | `socketio.async_manager.AsyncManager.connect` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_ليف_روم` | `socketio.async_manager.AsyncManager.leave_room` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_يميت` | `socketio.async_manager.AsyncManager.emit` | دالة |
| `سوكت_آي_أو_اسينك_ماناجير_اسينك_ماناجير_ينتير_روم` | `socketio.async_manager.AsyncManager.enter_room` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك` | `socketio.async_namespace.AsyncClientNamespace` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك_استدعاء` | `socketio.async_namespace.AsyncClientNamespace.call` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك_تريجير_يفينت` | `socketio.async_namespace.AsyncClientNamespace.trigger_event` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك_ديسكونيكت` | `socketio.async_namespace.AsyncClientNamespace.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك_سيند` | `socketio.async_namespace.AsyncClientNamespace.send` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك_هل_اسينسيو_باسيد` | `socketio.async_namespace.AsyncClientNamespace.is_asyncio_based` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_كلينت_ناميسباك_يميت` | `socketio.async_namespace.AsyncClientNamespace.emit` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك` | `socketio.async_namespace.AsyncNamespace` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_أغلق_روم` | `socketio.async_namespace.AsyncNamespace.close_room` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_استدعاء` | `socketio.async_namespace.AsyncNamespace.call` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_تريجير_يفينت` | `socketio.async_namespace.AsyncNamespace.trigger_event` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_جلب_سيسيون` | `socketio.async_namespace.AsyncNamespace.get_session` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_ديسكونيكت` | `socketio.async_namespace.AsyncNamespace.disconnect` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_ساف_سيسيون` | `socketio.async_namespace.AsyncNamespace.save_session` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_سيسيون` | `socketio.async_namespace.AsyncNamespace.session` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_سيند` | `socketio.async_namespace.AsyncNamespace.send` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_ليف_روم` | `socketio.async_namespace.AsyncNamespace.leave_room` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_هل_اسينسيو_باسيد` | `socketio.async_namespace.AsyncNamespace.is_asyncio_based` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_يميت` | `socketio.async_namespace.AsyncNamespace.emit` | دالة |
| `سوكت_آي_أو_اسينك_ناميسباك_اسينك_ناميسباك_ينتير_روم` | `socketio.async_namespace.AsyncNamespace.enter_room` | دالة |
| `سوكت_آي_أو_اسينك_يوبيكا_ماناجير_اسينك_يو_بيكا_ماناجير` | `socketio.async_aiopika_manager.AsyncAioPikaManager` | دالة |
| `سوكت_آي_أو_باكيت_باكيت` | `socketio.packet.Packet` | دالة |
| `سوكت_آي_أو_باكيت_باكيت_أضف_اتاتشمينت` | `socketio.packet.Packet.add_attachment` | دالة |
| `سوكت_آي_أو_باكيت_باكيت_بيانات_هل_بيناري` | `socketio.packet.Packet.data_is_binary` | دالة |
| `سوكت_آي_أو_باكيت_باكيت_ديكود` | `socketio.packet.Packet.decode` | دالة |
| `سوكت_آي_أو_باكيت_باكيت_ديكونستروكت_بيناري` | `socketio.packet.Packet.deconstruct_binary` | دالة |
| `سوكت_آي_أو_باكيت_باكيت_ريكونستروكت_بيناري` | `socketio.packet.Packet.reconstruct_binary` | دالة |
| `سوكت_آي_أو_باكيت_باكيت_ينكود` | `socketio.packet.Packet.encode` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير` | `socketio.pubsub_manager.PubSubManager` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_أغلق_روم` | `socketio.pubsub_manager.PubSubManager.close_room` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_ديسكونيكت` | `socketio.pubsub_manager.PubSubManager.disconnect` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_كان_ديسكونيكت` | `socketio.pubsub_manager.PubSubManager.can_disconnect` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_ليف_روم` | `socketio.pubsub_manager.PubSubManager.leave_room` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_يميت` | `socketio.pubsub_manager.PubSubManager.emit` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_ينتير_روم` | `socketio.pubsub_manager.PubSubManager.enter_room` | دالة |
| `سوكت_آي_أو_بوبسوب_ماناجير_بوب_سوب_ماناجير_ينيتياليز` | `socketio.pubsub_manager.PubSubManager.initialize` | دالة |
| `سوكت_آي_أو_تورنادو_جلب_تورنادو_هاندلير` | `socketio.tornado.get_tornado_handler` | دالة |
| `سوكت_آي_أو_ريديس_ماناجير_بارس_ريديس_سينتينيل_ورل` | `socketio.redis_manager.parse_redis_sentinel_url` | دالة |
| `سوكت_آي_أو_ريديس_ماناجير_ريديس_ماناجير` | `socketio.redis_manager.RedisManager` | دالة |
| `سوكت_آي_أو_ريديس_ماناجير_ريديس_ماناجير_ينيتياليز` | `socketio.redis_manager.RedisManager.initialize` | دالة |
| `سوكت_آي_أو_زمق_ماناجير_زمق_ماناجير` | `socketio.zmq_manager.ZmqManager` | دالة |
| `سوكت_آي_أو_زمق_ماناجير_زمق_ماناجير_زمق_ليستين` | `socketio.zmq_manager.ZmqManager.zmq_listen` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير` | `socketio.server.Server` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_أغلق_روم` | `socketio.server.Server.close_room` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_استدعاء` | `socketio.server.Server.call` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_بدء_باكجراوند_تاسك` | `socketio.server.Server.start_background_task` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_جلب_سيسيون` | `socketio.server.Server.get_session` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_ديسكونيكت` | `socketio.server.Server.disconnect` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_ساف_سيسيون` | `socketio.server.Server.save_session` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_سيسيون` | `socketio.server.Server.session` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_سيند` | `socketio.server.Server.send` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_شوتدون` | `socketio.server.Server.shutdown` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_ليف_روم` | `socketio.server.Server.leave_room` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_نوم` | `socketio.server.Server.sleep` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_هاندل_ريكويست` | `socketio.server.Server.handle_request` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_يميت` | `socketio.server.Server.emit` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_ينتير_روم` | `socketio.server.Server.enter_room` | دالة |
| `سوكت_آي_أو_سيرفير_سيرفير_ينسترومينت` | `socketio.server.Server.instrument` | دالة |
| `سوكت_آي_أو_سيمبل_كلينت_سيمبل_كلينت` | `socketio.simple_client.SimpleClient` | دالة |
| `سوكت_آي_أو_سيمبل_كلينت_سيمبل_كلينت_استدعاء` | `socketio.simple_client.SimpleClient.call` | دالة |
| `سوكت_آي_أو_سيمبل_كلينت_سيمبل_كلينت_ديسكونيكت` | `socketio.simple_client.SimpleClient.disconnect` | دالة |
| `سوكت_آي_أو_سيمبل_كلينت_سيمبل_كلينت_ريسيف` | `socketio.simple_client.SimpleClient.receive` | دالة |
| `سوكت_آي_أو_سيمبل_كلينت_سيمبل_كلينت_كونيكت` | `socketio.simple_client.SimpleClient.connect` | دالة |
| `سوكت_آي_أو_سيمبل_كلينت_سيمبل_كلينت_يميت` | `socketio.simple_client.SimpleClient.emit` | دالة |
| `سوكت_آي_أو_كافكا_ماناجير_كافكا_ماناجير` | `socketio.kafka_manager.KafkaManager` | دالة |
| `سوكت_آي_أو_كلينت_كلينت` | `socketio.client.Client` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_استدعاء` | `socketio.client.Client.call` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_انتظار` | `socketio.client.Client.wait` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_بدء_باكجراوند_تاسك` | `socketio.client.Client.start_background_task` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_ديسكونيكت` | `socketio.client.Client.disconnect` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_سيند` | `socketio.client.Client.send` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_شوتدون` | `socketio.client.Client.shutdown` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_كونيكت` | `socketio.client.Client.connect` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_نوم` | `socketio.client.Client.sleep` | دالة |
| `سوكت_آي_أو_كلينت_كلينت_يميت` | `socketio.client.Client.emit` | دالة |
| `سوكت_آي_أو_كومبو_ماناجير_كومبو_ماناجير` | `socketio.kombu_manager.KombuManager` | دالة |
| `سوكت_آي_أو_كومبو_ماناجير_كومبو_ماناجير_ينيتياليز` | `socketio.kombu_manager.KombuManager.initialize` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير` | `socketio.manager.Manager` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_أغلق_روم` | `socketio.manager.Manager.close_room` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_تريجير_رد_نداء` | `socketio.manager.Manager.trigger_callback` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_ديسكونيكت` | `socketio.manager.Manager.disconnect` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_كان_ديسكونيكت` | `socketio.manager.Manager.can_disconnect` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_ليف_روم` | `socketio.manager.Manager.leave_room` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_يميت` | `socketio.manager.Manager.emit` | دالة |
| `سوكت_آي_أو_ماناجير_ماناجير_ينتير_روم` | `socketio.manager.Manager.enter_room` | دالة |
| `سوكت_آي_أو_مسجباك_باكيت_مسج_باك_باكيت` | `socketio.msgpack_packet.MsgPackPacket` | دالة |
| `سوكت_آي_أو_مسجباك_باكيت_مسج_باك_باكيت_ديكود` | `socketio.msgpack_packet.MsgPackPacket.decode` | دالة |
| `سوكت_آي_أو_مسجباك_باكيت_مسج_باك_باكيت_كونفيجور` | `socketio.msgpack_packet.MsgPackPacket.configure` | دالة |
| `سوكت_آي_أو_مسجباك_باكيت_مسج_باك_باكيت_ينكود` | `socketio.msgpack_packet.MsgPackPacket.encode` | دالة |
| `سوكت_آي_أو_ميدليوار_WSGI_اب` | `socketio.middleware.WSGIApp` | دالة |
| `سوكت_آي_أو_ميدليوار_ميدليوار` | `socketio.middleware.Middleware` | دالة |
| `سوكت_آي_أو_ناميسباك_كلينت_ناميسباك` | `socketio.namespace.ClientNamespace` | دالة |
| `سوكت_آي_أو_ناميسباك_كلينت_ناميسباك_استدعاء` | `socketio.namespace.ClientNamespace.call` | دالة |
| `سوكت_آي_أو_ناميسباك_كلينت_ناميسباك_تريجير_يفينت` | `socketio.namespace.ClientNamespace.trigger_event` | دالة |
| `سوكت_آي_أو_ناميسباك_كلينت_ناميسباك_ديسكونيكت` | `socketio.namespace.ClientNamespace.disconnect` | دالة |
| `سوكت_آي_أو_ناميسباك_كلينت_ناميسباك_سيند` | `socketio.namespace.ClientNamespace.send` | دالة |
| `سوكت_آي_أو_ناميسباك_كلينت_ناميسباك_يميت` | `socketio.namespace.ClientNamespace.emit` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك` | `socketio.namespace.Namespace` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_أغلق_روم` | `socketio.namespace.Namespace.close_room` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_استدعاء` | `socketio.namespace.Namespace.call` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_تريجير_يفينت` | `socketio.namespace.Namespace.trigger_event` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_جلب_سيسيون` | `socketio.namespace.Namespace.get_session` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_ديسكونيكت` | `socketio.namespace.Namespace.disconnect` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_ساف_سيسيون` | `socketio.namespace.Namespace.save_session` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_سيسيون` | `socketio.namespace.Namespace.session` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_سيند` | `socketio.namespace.Namespace.send` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_ليف_روم` | `socketio.namespace.Namespace.leave_room` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_يميت` | `socketio.namespace.Namespace.emit` | دالة |
| `سوكت_آي_أو_ناميسباك_ناميسباك_ينتير_روم` | `socketio.namespace.Namespace.enter_room` | دالة |
| `سوكت_آي_أو_يكسيبتيونس_باد_ناميسباك_خطأ` | `socketio.exceptions.BadNamespaceError` | دالة |
| `سوكت_آي_أو_يكسيبتيونس_ديسكونيكتيد_خطأ` | `socketio.exceptions.DisconnectedError` | دالة |
| `سوكت_آي_أو_يكسيبتيونس_سوكيت_IO_خطأ` | `socketio.exceptions.SocketIOError` | دالة |
| `سوكت_آي_أو_يكسيبتيونس_كونيكتيون_خطأ` | `socketio.exceptions.ConnectionError` | دالة |
| `سوكت_آي_أو_يكسيبتيونس_كونيكتيون_ريفوسيد_خطأ` | `socketio.exceptions.ConnectionRefusedError` | دالة |
| `سوكت_آي_أو_يكسيبتيونس_مهلة_خطأ` | `socketio.exceptions.TimeoutError` | دالة |
| `سوكت_آي_أو_ادمين_PID` | `socketio.admin.PID` | ثابت |
| `سوكت_آي_أو_ادمين_هوستنام` | `socketio.admin.HOSTNAME` | ثابت |
| `سوكت_آي_أو_اسينك_ادمين_PID` | `socketio.async_admin.PID` | ثابت |
| `سوكت_آي_أو_اسينك_ادمين_هوستنام` | `socketio.async_admin.HOSTNAME` | ثابت |
| `سوكت_آي_أو_باكيت_ACK` | `socketio.packet.ACK` | ثابت |
| `سوكت_آي_أو_باكيت_EVENT` | `socketio.packet.EVENT` | ثابت |
| `سوكت_آي_أو_باكيت_بيناري_ACK` | `socketio.packet.BINARY_ACK` | ثابت |
| `سوكت_آي_أو_باكيت_بيناري_EVENT` | `socketio.packet.BINARY_EVENT` | ثابت |
| `سوكت_آي_أو_باكيت_ديسكونيكت` | `socketio.packet.DISCONNECT` | ثابت |
| `سوكت_آي_أو_باكيت_كونيكت` | `socketio.packet.CONNECT` | ثابت |
| `سوكت_آي_أو_باكيت_كونيكت_ERROR` | `socketio.packet.CONNECT_ERROR` | ثابت |
