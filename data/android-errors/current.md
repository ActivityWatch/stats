# Android error clusters: net.activitywatch.android

Collected: 2026-12-25T15:25:56.613352Z. Window: 2026-12-18T15:00:00Z → 2026-12-25T15:00:00Z (UTC).
Type: all; ranked by reports; limit: 100; truncated: false.

Counts are reports in the query window, not users or lifetime totals. Severity is unclassified. Play-reported causes are root-cause hypotheses, not confirmed diagnoses.
Missing clusters are not observed in this selection; they are not proven fixed. Play may regroup issues and change their IDs.

Comparison: comparable. Previous collection: 2026-12-24T15:21:38.450282Z.

| Reports | Δ reports | Type | Play-reported cause / location | Sample version | Identity | Disposition |
| ---: | ---: | --- | --- | --- | --- | --- |
| 288 | +9 | CRASH | net.activitywatch.android.widget.CategoryTimeWidgetProvider$onUpdate$1.invokeSuspend / java.lang.IllegalStateException | 48 | apps/net.activitywatch.android/b2672fd447e8036e240d9aefe4f42609 |  |
| 128 | -1 | CRASH | net.activitywatch.android.watcher.ChromeWatcher.onAccessibilityEvent / java.lang.NullPointerException | 33 | apps/net.activitywatch.android/3c8380ce670f33fc301e91d197b2e6d7 |  |
| 53 | -4 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/fafcd6baf9a994f3e201c0f80d5d6448 |  |
| 26 | +1 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/416f09e014599ddb562b8bf40b15e470 |  |
| 20 | +2 | CRASH | net.activitywatch.android.BackgroundService.onCreate / android.app.ForegroundServiceStartNotAllowedException | 40 | apps/net.activitywatch.android/b422f7bf3b71b095ad1cf06a3079e0f0 |  |
| 18 | +1 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by main thread waiting for too long | 48 | apps/net.activitywatch.android/342cb62ccb72f9e686077c6932a6566d |  |
| 8 | +1 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.watcher.LOG_DATA cmp=net.activitywatch.android/.watcher.AlarmReceiver } | 48 | apps/net.activitywatch.android/cfbeed174a288097da0bbfe6ae206485 |  |
| 6 | -2 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/4e631c560d1c72e34bf2c31fa301f552 |  |
| 6 | +1 | APPLICATION_NOT_RESPONDING | Native method - android.os.MessageQueue.nativePollOnce / Broadcast of Intent { act=net.activitywatch.android.watcher.LOG_DATA cmp=net.activitywatch.android/.watcher.AlarmReceiver } | 40 | apps/net.activitywatch.android/6396e9f50a96924afe0545faaa4c0c16 |  |
| 6 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.widget.ACTION_PERIODIC_UPDATE cmp=net.activitywatch.android/.widget.CategoryTimeWidgetProvider } | 48 | apps/net.activitywatch.android/9f63d50cc201ba073e077e0114ea4361 |  |
| 5 | -1 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by thread waiting for a binder transaction | 48 | apps/net.activitywatch.android/20cc5cada67eb9953b2fa06052b49aa0 |  |
| 5 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by main thread waiting for too long | 48 | apps/net.activitywatch.android/483defa1cc8dece9ce8dc0afd15945ce |  |
| 5 | -1 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.SYNC_ALARM cmp=net.activitywatch.android/.SyncAlarmReceiver } | 48 | apps/net.activitywatch.android/6f64b9c122b206c8062bab96ed13ed2f |  |
| 4 | +2 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.watcher.LOG_DATA cmp=net.activitywatch.android/.watcher.AlarmReceiver } | 48 | apps/net.activitywatch.android/7d6e4128f051ed94ed63e44db20188f2 |  |
| 3 | +2 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/52c7ca3106feacbfe42d248f6b5c34d4 |  |
| 2 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by slow operations in main thread | 48 | apps/net.activitywatch.android/100d556ce1e16d0a7fda78254545177c |  |
| 2 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.widget.ACTION_PERIODIC_UPDATE cmp=net.activitywatch.android/.widget.CategoryTimeWidgetProvider } | 48 | apps/net.activitywatch.android/1156fa597332dcdaa675dbe43ef7e748 |  |
| 2 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by thread waiting for a binder transaction | 48 | apps/net.activitywatch.android/12259c33ea4f9193309333a6ff95a75f |  |
| 2 | +0 | CRASH | [libc.so] abort / SIGABRT | 48 | apps/net.activitywatch.android/59ad7a88a31195c6a83a30c3d7a91aef |  |
| 2 | -3 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.SYNC_ALARM cmp=net.activitywatch.android/.SyncAlarmReceiver } | 48 | apps/net.activitywatch.android/9f8ad4382defcbed2073a24534d80523 |  |
| 2 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.watcher.LOG_DATA cmp=net.activitywatch.android/.watcher.AlarmReceiver } | 48 | apps/net.activitywatch.android/c4673c075596963f8756838b80f68929 |  |
| 2 | -1 | CRASH | android.app.ActivityThread.throwRemoteServiceException / android.app.ForegroundServiceDidNotStartInTimeException | 48 | apps/net.activitywatch.android/d8241f2d6ddc185210f2b4d7f5452c52 |  |
| 2 | +0 | APPLICATION_NOT_RESPONDING | [split_config.arm64_v8a.apk!libaw_server.so] std::thread::park::h2df2c6ba953f3b4f / Broadcast of Intent { act=net.activitywatch.android.watcher.LOG_DATA cmp=net.activitywatch.android/.watcher.AlarmReceiver } | 33 | apps/net.activitywatch.android/da588d654c7d04a5af91d90a9e704d63 |  |
| 2 | +0 | NON_FATAL | [split_config.arm64_v8a.apk!libaw_server.so] core::str::converts::from_utf8::he81099e3d1b53893 / SIGSEGV | 33 | apps/net.activitywatch.android/db102093970fe8e10de66b1736aad68c |  |
| 1 | — | APPLICATION_NOT_RESPONDING | Native method - java.lang.Object.wait / Broadcast of Intent { act=net.activitywatch.android.widget.ACTION_PERIODIC_UPDATE cmp=net.activitywatch.android/.widget.CategoryTimeWidgetProvider } | 48 | apps/net.activitywatch.android/08344b4d88c344a7c4ecec0a07ca278c |  |
| 1 | — | CRASH | android.app.ActivityThread.generateForegroundServiceDidNotStartInTimeException / android.app.RemoteServiceException$ForegroundServiceDidNotStartInTimeException | 48 | apps/net.activitywatch.android/094be26dfaa9d03ce89d451adb58f959 |  |
| 1 | +0 | CRASH | [split_config.arm64_v8a.apk!libaw_server.so] std::sys::unix::abort_internal::he689c86946e6e57e / SIGABRT | 33 | apps/net.activitywatch.android/15011c986469cf4e3b928558bc4044e6 |  |
| 1 | +0 | CRASH | [libc.so] __findenv / SIGSEGV | 48 | apps/net.activitywatch.android/1908458210d4bdf19c2bb6c03d9e702d |  |
| 1 | +0 | CRASH | [split_config.arm64_v8a.apk!libaw_server.so] std::sys::unix::abort_internal::he689c86946e6e57e / SIGABRT | 33 | apps/net.activitywatch.android/1c7edf2f738063a85e289df57aa0bc28 |  |
| 1 | +0 | CRASH | net.activitywatch.android.fragments.WebUIFragment$onCreateView$MyWebViewClient.shouldOverrideUrlLoading / android.content.ActivityNotFoundException | 48 | apps/net.activitywatch.android/1cc8b99ea0d2beecc509733ad358c5d2 |  |
| 1 | — | APPLICATION_NOT_RESPONDING | Native method - android.os.MessageQueue.nativePollOnce / Root cause for this ANR is unknown | 48 | apps/net.activitywatch.android/229824112319d5bdbf28408669b612ad |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/2c5be2a25361879f3bb63154446695ff |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by thread waiting for a binder transaction | 48 | apps/net.activitywatch.android/3142416445de06f3ec5a076f0f07c29f |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | [libart.so] art::DumpNativeStack / ANR triggered by slow operations in blamed thread | 48 | apps/net.activitywatch.android/3dfe15da0fce008da6a36d34e5a65ada |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by slow operations in main thread | 48 | apps/net.activitywatch.android/40b974a8e7cfe46ba65b817e88826378 |  |
| 1 | -1 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by thread waiting for a binder transaction | 48 | apps/net.activitywatch.android/7a6909bcb802b53a1c14c1f93a61fb41 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by thread waiting for a binder transaction | 48 | apps/net.activitywatch.android/82c04acc69cc27d283b8e2d83c41ff36 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | [libart.so] art::DumpNativeStack / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/8544258f2a56c8af66ccf556f775c012 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=android.appwidget.action.APPWIDGET_UPDATE cmp=net.activitywatch.android/.widget.CategoryTimeWidgetProvider } | 48 | apps/net.activitywatch.android/929cbca654c5b75f31b7f09bd396af48 |  |
| 1 | +0 | CRASH | [base.apk] c5.j.b / SIGABRT | 48 | apps/net.activitywatch.android/981f0e2962945e83055211ee147cac1e |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | Native method - android.os.MessageQueue.nativePollOnce / Root cause for this ANR is unknown | 48 | apps/net.activitywatch.android/d6f045ccd040889d1a975d071fe8a68a |  |
| 1 | +0 | CRASH | android.app.ActivityThread.handleCreateService / android.os.DeadSystemRuntimeException | 48 | apps/net.activitywatch.android/d77712b00f507d3514ccc342ad5ab6b4 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.widget.ACTION_PERIODIC_UPDATE cmp=net.activitywatch.android/.widget.CategoryTimeWidgetProvider } | 48 | apps/net.activitywatch.android/da21f9375266261bb87676c2a2f68de9 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by main thread waiting for too long | 48 | apps/net.activitywatch.android/db2c4f3d5fc5b60a1271024b65685e9e |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeTraversalKt$findNodeIn$1.invoke / Executing service net.activitywatch.android/androidx.work.impl.background.systemjob.SystemJobService | 48 | apps/net.activitywatch.android/df3fbd887e1648716eba3041ec451387 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Broadcast of Intent { act=net.activitywatch.android.SYNC_ALARM cmp=net.activitywatch.android/.SyncAlarmReceiver } | 48 | apps/net.activitywatch.android/ec2cdabedea4c7c7a644c3aaea93b9f0 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / ANR triggered by main thread waiting for too long | 48 | apps/net.activitywatch.android/ec9111b650d77bb233f18e1f9aaa7670 |  |
| 1 | +0 | APPLICATION_NOT_RESPONDING | net.activitywatch.android.watcher.AccessibilityNodeOps.getChild / Executing service net.activitywatch.android/.BackgroundService | 48 | apps/net.activitywatch.android/f247c5c25ebd9f50af9c8c2912342101 |  |
| 1 | +0 | CRASH | [libc.so] __findenv / SIGSEGV | 48 | apps/net.activitywatch.android/f31fc664f3ff23e285dc6eb030e604d6 |  |

Newly observed: apps/net.activitywatch.android/08344b4d88c344a7c4ecec0a07ca278c, apps/net.activitywatch.android/094be26dfaa9d03ce89d451adb58f959, apps/net.activitywatch.android/229824112319d5bdbf28408669b612ad

Not observed: apps/net.activitywatch.android/6c6ac0549579f6753489965ac163be73, apps/net.activitywatch.android/e0bce7ab5fb8d9cf62b602ae457e0f1b

Sample versions identify one report, not all affected versions. Use the Play issue and release-track data to verify a fix in the shipped version.
