# gKD 智能检测与暂停功能分析

## 1. 功能概述

gKD 的智能检测与暂停功能是其核心特性之一，主要用于：

- **智能检测**：实时监测当前运行的应用
- **应用识别**：识别应用是否在黑名单中
- **自动暂停**：当检测到黑名单应用时，自动暂停无障碍服务的操作
- **无缝恢复**：当切换到非黑名单应用时，自动恢复无障碍服务

## 2. 核心实现原理

### 2.1 应用检测机制

gKD 通过多种方式检测当前运行的应用：

1. **无障碍事件检测**：通过监听 `AccessibilityEvent` 获取应用信息
2. **窗口节点检测**：通过 `safeActiveWindow` 获取当前活动窗口的应用 ID
3. **系统服务检测**：通过 `shizukuContextFlow` 获取顶层组件信息

关键代码：

```kotlin
// 无障碍事件处理
fun onA11yEvent(event: AccessibilityEvent?) {
    if (!effective) return
    if (!event.isUseful()) return
    // ... 事件过滤逻辑 ...
    val a11yEvent = event.toA11yEvent() ?: return
    // ... 事件处理逻辑 ...
    synchronized(eventDeque) { eventDeque.addLast(a11yEvent) }
    scope.launch(eventDispatcher) { consumeEvent(a11yEvent) }
}

// 事件消费与应用检测
private suspend fun consumeEvent(headEvent: A11yEvent) {
    // ... 事件处理 ...
    val evAppId = latestEvent.appId
    val oldAppId = topActivityFlow.value.appId
    val rightAppId = if (oldAppId == evAppId) {
        evAppId
    } else {
        getTimeoutAppId() ?: return
    }
    // ... 更新 topActivity ...
}

// 超时获取应用 ID（防止阻塞）
private suspend fun getTimeoutAppId(): String? {
    if (lastAppId != null && System.currentTimeMillis() - lastGetAppIdTime <= 100) return lastAppId
    lastAppId = withTimeoutOrNull(100) {
        runInterruptible(Dispatchers.IO) { safeActiveWindowAppId }
    } ?: shizukuContextFlow.value.topCpn()?.packageName
    lastGetAppIdTime = System.currentTimeMillis()
    return lastAppId
}
```
[A11yRuleEngine.kt](file:///workspace/app/src/main/kotlin/li/songe/gkd/a11y/A11yRuleEngine.kt)

### 2.2 黑名单管理系统

gKD 的黑名单管理系统由以下部分组成：

1. **默认黑名单**：内置的系统应用和常用应用
2. **用户自定义黑名单**：用户手动添加的应用
3. **实际黑名单**：根据配置动态组合的黑名单

关键代码：

```kotlin
// 实际黑名单（根据配置选择）
val actualBlockA11yAppList: Set<String>
    get() = if (storeFlow.value.blockA11yAppListFollowMatch) {
        blockMatchAppListFlow.value
    } else {
        blockA11yAppListFlow.value
    }

// 默认黑名单生成
fun getDefaultBlockList(): Set<String> {
    val set = hashSetOf(META.appId, systemUiAppId)
    listOf(
        Intent.ACTION_MAIN to Intent.CATEGORY_HOME,
        Intent.ACTION_MAIN to Intent.CATEGORY_APP_GALLERY,
        // ... 其他系统应用类别 ...
    ).forEach {
        app.resolveAppId(it.first, it.second)?.let(set::add)
    }
    return set
}
```
[StoreExt.kt](file:///workspace/app/src/main/kotlin/li/songe/gkd/store/StoreExt.kt)
[Others.kt](file:///workspace/app/src/main/kotlin/li/songe/gkd/util/Others.kt)

### 2.3 智能暂停机制

当检测到黑名单应用时，gKD 会自动暂停无障碍服务的操作：

1. **服务连接时检测**：在无障碍服务连接时检测当前应用
2. **事件处理时检测**：在处理无障碍事件时检测应用
3. **规则匹配前检测**：在执行规则匹配前检测应用

关键代码：

```kotlin
// 无障碍服务连接时的检测
fun onA11yConnected() {
    val serviceTime = System.currentTimeMillis()
    latestServiceMode.value = service.mode.value
    latestServiceTime.value = serviceTime
    if (storeFlow.value.enableBlockA11yAppList && !actualBlockA11yAppList.contains(topAppIdFlow.value)) {
        startQueryJob(byForced = true)
    }
    // ... 其他逻辑 ...
}

// 规则匹配前的检测
private suspend fun queryAction(
    byEvent: A11yEvent? = null,
    byForced: Boolean = false,
    delayRule: ResolvedRule? = null,
) {
    // ... 事件处理 ...
    val activityRule = activityRuleFlow.value
    if (activityRule.skipMatch) {
        // 如果当前应用没有规则/暂停匹配, 则不去调用获取事件节点避免阻塞
        return
    }
    // ... 规则匹配逻辑 ...
}
```
[A11yRuleEngine.kt](file:///workspace/app/src/main/kotlin/li/songe/gkd/a11y/A11yRuleEngine.kt)

### 2.4 事件过滤与优化

gKD 实现了多种事件过滤和优化机制，确保系统运行流畅：

1. **事件类型过滤**：过滤无用的事件类型
2. **时间间隔过滤**：防止事件触发过于频繁
3. **应用特定过滤**：对系统 UI 和输入法等特殊应用进行过滤
4. **超时处理**：防止获取应用信息时阻塞

关键代码：

```kotlin
// 事件类型和频率过滤
if (event.eventType == CONTENT_CHANGED) {
    if (!isInteractive) return // 屏幕关闭后仍然有无障碍事件
    if (event.packageName == systemUiAppId && event.packageName != topActivityFlow.value.appId) return
}

// 输入法事件过滤
if (event.packageName == imeAppId && topActivityFlow.value.appId != imeAppId) {
    if (event.recordCount == 0 && event.action == 0 && !event.isFullScreen) return
}

// 内容变更事件频率控制
if (a11yEvent.type == CONTENT_CHANGED) {
    // 防止 content 类型事件过快
    if (a11yEvent.time - lastContentEventTime < 100 && a11yEvent.time - appChangeTime > 5000 && a11yEvent.time - lastTriggerTime > 3000) {
        return
    }
    lastContentEventTime = a11yEvent.time
}
```
[A11yRuleEngine.kt](file:///workspace/app/src/main/kotlin/li/songe/gkd/a11y/A11yRuleEngine.kt)

## 3. 工作流程

### 3.1 初始化流程

1. **服务启动**：无障碍服务启动
2. **连接检测**：调用 `onA11yConnected()` 方法
3. **应用检测**：检测当前运行的应用
4. **黑名单检查**：检查应用是否在黑名单中
5. **服务初始化**：根据检查结果决定是否启动查询任务

### 3.2 运行时流程

1. **事件监听**：监听无障碍事件
2. **事件过滤**：过滤无用事件
3. **应用识别**：识别事件来源应用
4. **黑名单检查**：检查应用是否在黑名单中
5. **暂停/恢复**：根据检查结果决定是否执行规则匹配

### 3.3 应用切换流程

1. **事件检测**：检测到应用切换事件
2. **应用识别**：识别新的前台应用
3. **黑名单检查**：检查新应用是否在黑名单中
4. **状态更新**：更新 topActivity 状态
5. **服务调整**：根据检查结果调整无障碍服务状态

## 4. 关键组件与模块

### 4.1 A11yRuleEngine

核心引擎，负责处理无障碍事件和规则匹配：

- **事件处理**：处理无障碍事件并提取应用信息
- **应用检测**：检测当前运行的应用
- **规则匹配**：根据规则执行自动化操作
- **黑名单检查**：检查应用是否在黑名单中

### 4.2 Store 模块

负责存储和管理配置信息：

- **黑名单管理**：存储和管理应用黑名单
- **配置管理**：管理用户配置和默认设置
- **状态同步**：确保配置变更实时生效

### 4.3 A11yContext

提供无障碍上下文和节点操作：

- **节点查询**：查询和操作无障碍节点
- **缓存管理**：管理节点缓存以提高性能
- **规则匹配**：执行规则匹配逻辑

## 5. 技术亮点

### 5.1 多维度应用检测

gKD 通过多种方式检测当前应用，确保检测结果的准确性：

- **无障碍事件**：实时获取应用切换事件
- **窗口节点**：直接获取当前活动窗口信息
- **系统服务**：通过系统服务获取顶层组件信息

### 5.2 智能黑名单管理

- **默认黑名单**：内置常见系统应用
- **用户自定义**：支持用户手动添加应用
- **动态切换**：支持跟随匹配黑名单或使用独立黑名单

### 5.3 性能优化

- **事件过滤**：过滤无用事件，减少处理开销
- **超时处理**：防止获取应用信息时阻塞
- **缓存机制**：缓存应用信息和节点信息
- **并发处理**：使用协程和调度器优化并发处理

### 5.4 安全性考虑

- **最小权限**：仅在必要时使用无障碍权限
- **自动暂停**：在敏感应用中自动暂停无障碍操作
- **用户控制**：提供用户配置选项，让用户决定哪些应用需要暂停

## 6. 代码优化建议

### 6.1 性能优化

1. **事件处理优化**：
   - 考虑使用更高效的事件过滤算法
   - 优化事件队列处理，减少内存占用

2. **应用检测优化**：
   - 考虑使用系统 API 直接获取前台应用，减少无障碍事件依赖
   - 优化应用检测的超时处理，提高响应速度

### 6.2 功能增强

1. **黑名单管理增强**：
   - 增加黑名单分类功能，如系统应用、金融应用、社交应用等
   - 提供黑名单导入/导出功能，方便用户备份和分享

2. **智能检测增强**：
   - 增加应用类型自动识别功能，自动将银行、支付等敏感应用添加到黑名单
   - 提供机器学习模型，根据用户使用习惯自动调整黑名单

3. **用户体验增强**：
   - 增加黑名单应用的通知提醒，告知用户无障碍服务已暂停
   - 提供黑名单应用的快捷设置入口，方便用户快速调整

## 7. 实现指南

### 7.1 基础架构

1. **服务架构**：
   - 创建无障碍服务，继承 `AccessibilityService`
   - 实现事件处理和应用检测逻辑

2. **存储架构**：
   - 使用 `Flow` 管理配置状态
   - 实现配置持久化和加载

3. **检测架构**：
   - 实现多维度应用检测机制
   - 优化检测性能和准确性

### 7.2 核心实现步骤

1. **创建无障碍服务**：
   - 继承 `AccessibilityService`
   - 实现 `onAccessibilityEvent` 方法

2. **实现应用检测**：
   - 从 `AccessibilityEvent` 中提取应用信息
   - 实现窗口节点检测
   - 集成系统服务检测

3. **实现黑名单管理**：
   - 创建黑名单存储和管理机制
   - 实现默认黑名单和用户自定义黑名单

4. **实现智能暂停**：
   - 在事件处理中检查应用是否在黑名单中
   - 在规则匹配前检查应用是否在黑名单中
   - 实现自动暂停和恢复逻辑

5. **优化性能**：
   - 实现事件过滤和优化
   - 实现缓存机制
   - 优化并发处理

## 8. 测试与调试

### 8.1 测试策略

1. **功能测试**：
   - 测试应用检测的准确性
   - 测试黑名单管理功能
   - 测试智能暂停和恢复功能

2. **性能测试**：
   - 测试事件处理的响应速度
   - 测试应用检测的性能开销
   - 测试系统资源占用

3. **兼容性测试**：
   - 测试不同 Android 版本的兼容性
   - 测试不同应用的兼容性
   - 测试不同设备的兼容性

### 8.2 调试技巧

1. **日志调试**：
   - 开启 debug 模式，查看详细日志
   - 记录事件处理和应用检测的详细信息

2. **性能分析**：
   - 使用 Android Profiler 分析性能
   - 监控内存和 CPU 使用情况

3. **问题排查**：
   - 分析应用检测失败的原因
   - 排查黑名单管理的问题
   - 解决性能瓶颈

## 9. 总结

gKD 的智能检测与暂停功能是一项非常实用的技术，它通过以下方式实现了无障碍服务的智能管理：

- **多维度应用检测**：确保准确识别当前运行的应用
- **智能黑名单管理**：自动避开敏感应用
- **性能优化**：确保系统运行流畅
- **用户友好**：提供灵活的配置选项

这种设计不仅提高了无障碍服务的安全性和可靠性，也为用户提供了更好的使用体验。对于开发类似应用的开发者来说，gKD 的实现方案是一个很好的参考。

通过学习和借鉴 gKD 的智能检测与暂停功能，开发者可以构建更加安全、高效、用户友好的无障碍应用，为用户提供更好的服务。