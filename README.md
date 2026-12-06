# 光影拾遗 CineAtlas —— 移动应用开发 第四次大作业

> **主题：OkHttp 网络请求 + Gson 数据解析 + RecyclerView 列表渲染**
> 影视数据类 App。列表页展示电影/剧集，点击进入详情页，支持搜索、分类切换、分页加载。
> 异步方式采用 **协程（lifecycleScope + suspend 挂起函数）**。

---

## 一、作业要求对照表

| # | 作业要求 | 实现位置 | 完成情况 |
|---|---------|---------|---------|
| **1** | 页面主体为 RecyclerView 列表 | `res/layout/activity_movie_list.xml` → `RecyclerView` | ✅ |
| **2** | 页面加载完成后自动发起 GET 网络请求 | `MovieListActivity.onCreate()` → `viewModel.loadFirstPage()` | ✅ 进入页面即自动请求，无需手动点击 |
| **3** | 异步获取远程 JSON 数据 | `network/CallAwait.kt` 的 `Call.await()`，把 OkHttp 回调桥接为 `suspend` 函数 | ✅ 全链路协程，无回调地狱 |
| **4** | 通过 Gson 将 JSON 数据解析为实体类集合 | `data/remote/TmdbApi.getPage()` / `TvmazeApi.getList()` 中 `gson.fromJson(...)` | ✅ 两个数据源各自有独立 DTO |
| **5** | 解析完成后刷新 RecyclerView | `MovieAdapter`（`ListAdapter` + `DiffUtil`）→ `submitList(state.data)` | ✅ 增量局部刷新，不整屏重绘 |
| **6** | 根据接口返回字段合理设计列表条目布局 | `res/layout/item_movie.xml` | ✅ 海报 + 中文名 + 原名 + 星级评分 + 评分人数 + 年份 + 类型标签 + 简介摘要 + 数据源标识 |
| **7** | 异步方式二选一（子线程 / 协程） | 全文使用协程：`viewModelScope.launch` + `withContext(Dispatchers.IO)` + `suspend` | ✅ 采用「现代写法：协程」 |
| **8** | 完整可正常运行的 Android Kotlin 工程 | 整个 `app/` 模块 | ✅ `assembleDebug` 通过，产出 app-debug.apk |
| **9** | 程序运行成功截图 | 见提交材料 | — |
| **10** | 视频：说明接口地址与异步方式 | `docs/视频录制脚本.md` | ✅ 逐字稿已备好 |
| **附** | TMDB API Key 申请填写指引 | `docs/TMDB_API申请填写指南.md` | ✅ 逐字段照填，含可复制的英文描述 |

### 额外实现的功能（超出硬性要求的加分项）

| 功能 | 说明 | 实现位置 |
|------|------|---------|
| 双数据源自动降级 | 主源 TMDB 失败/未配 Key → 自动切 TVMaze，界面标注当前数据来源 | `data/repository/MovieRepository.kt` |
| 搜索 | 关键词搜索，350ms 防抖，切换数据源时同样自动降级 | `MovieListViewModel.onSearchQueryChanged()` |
| 分类切换 | 热门 / 趋势 / 高分三个分类 | `MovieCategory` 枚举 + 菜单 |
| 下拉刷新 | `SwipeRefreshLayout` | `activity_movie_list.xml` |
| 上拉分页 | 滚动到底自动加载下一页，底部进度指示 | `MovieListActivity` 的 `OnScrollListener` |
| 详情页 | 大图 + 简介 + 导演主演 + 时长类型 + 官方链接 | `MovieDetailActivity` |
| 空态 / 错误态 | 两套独立 UI，错误态带「重试」按钮 | `activity_movie_list.xml` |
| 网络状态提示 | 断网时顶部横幅提示 | `network/NetworkMonitor.kt` |
| 自定义评分控件 | `RatingView` 手绘五角星，支持半星 | `ui/widget/RatingView.kt` |
| 深色模式 | 完整 `values-night` 配色 | `res/values-night/` |
| 单元测试 | 18 个测试覆盖 Gson 解析、Mapper 映射与数据源 ID 约定 | `app/src/test/` |

---

## 二、接口说明

### 主数据源：TMDB（The Movie Database）

```
Base URL : https://api.tmdb.org/3/
鉴权     : ?api_key=<KEY>
语言     : language=zh-CN
```

| 用途 | 端点 |
|------|------|
| 热门列表 | `/movie/popular?page={n}&language=zh-CN` |
| 趋势榜单 | `/trending/movie/week?page={n}&language=zh-CN` |
| 高分榜单 | `/movie/top_rated?page={n}&language=zh-CN` |
| 关键词搜索 | `/search/movie?query={kw}&page={n}&language=zh-CN` |
| 影片详情 | `/movie/{id}?language=zh-CN&append_to_response=credits` |

海报地址：`https://image.tmdb.org/t/p/w342{poster_path}`

### 备数据源：TVMaze（免注册兜底）

```
Base URL : https://api.tvmaze.com/
```

| 用途 | 端点 |
|------|------|
| 剧集列表 | `/shows?page={n}` |
| 关键词搜索 | `/search/shows?q={kw}` |
| 剧集详情 | `/shows/{id}` |

### API Key 配置

TMDB 的接口需要一份密钥才能访问。**密钥申请步骤**：

1. 打开 https://www.themoviedb.org/ 注册账号并登录
2. 进入 https://www.themoviedb.org/settings/api
3. 找到 **API Key** 区块，按提示填写应用名称（随便填）、用途说明
4. 点击提交，页面会显示一串 **API Key (v3 auth)**，形如 `a1b2c3d4e5f6...`（约 32 位十六进制）
5. 全程免费，无需信用卡

拿到后填进项目根目录的 `local.properties`（该文件不会提交到版本库）：

```properties
sdk.dir=C\:\\Users\\Lenovo\\AppData\\Local\\Android\\Sdk
TMDB_API_KEY=a1b2c3d4e5f6...
```

**改完要重新编译才生效**（Key 是编译期通过 `BuildConfig` 注入的）：

```bash
./gradlew assembleDebug
```

然后重新安装 APK 即可。

### 配置前后有什么变化

| 对比项 | 未配置 Key（当前状态） | 配置 Key 后 |
|--------|---------------------|------------|
| 数据源 | TVMaze | **TMDB**（标题栏下方角标随之改变） |
| 内容类型 | 美剧/综艺等剧集 | **电影**（热门/趋势/高分榜都是电影） |
| 文本语言 | 英文原名 | **中文片名 + 中文简介**（`language=zh-CN`） |
| 详情页信息 | 无导演/主演、无评分人数 | **完整导演、主演、评分人数**（`append_to_response=credits`） |
| 搜索 | 一次返回全部，只展示前 20 条 | **支持翻页，可加载更多** |
| 分类 | 无意义（TVMaze 只有剧集） | 三个分类均有意义 |

> **注意**：`TMDB_API_KEY` 是你的个人密钥，不要上传到公开仓库或提交给老师。项目已配置 `.gitignore` 忽略 `local.properties`。
>
> **未配置 Key 也能完整演示**：App 自动降级到 TVMaze，列表、搜索、详情、下拉刷新、分页全部正常工作，只是内容是英文剧集。答辩现场即使网络出问题或忘记填 Key，也不会白屏。

---

## 三、架构设计

采用 **MVVM + Repository + 多源降级**，五层依赖严格单向向下。

```
┌───────────────────────────────────────────────────────────────┐
│ UI 层                                                          │
│   MovieListActivity        observe StateFlow → 渲染 UI          │
│   MovieAdapter             ListAdapter + DiffUtil 局部刷新      │
│   MovieDetailActivity      observe StateFlow → 渲染 UI          │
│   RatingView               自定义星级控件                        │
└───────────────▲───────────────────────────────────┬───────────┘
                │ StateFlow 推送                     │ 事件回调
┌───────────────┴───────────────────────────────────▼───────────┐
│ ViewModel 层                                                  │
│   MovieListViewModel    状态中转 + 搜索防抖 + 分页 + 取消旧请求  │
│   MovieDetailViewModel  详情加载与重试                          │
└───────────────▲───────────────────────────────────┬───────────┘
                │                                   │
┌───────────────┴───────────────────────────────────▼───────────┐
│ Repository 层                                                 │
│   MovieRepository      主源调度 · 失败自动降级 · 分页语义统一     │
└───────────────▲───────────────────────────────────┬───────────┘
                │                                   │
┌───────────────┴─────────────┐   ┌─────────────────▼───────────┐
│ DataSource 层               │   │ 网络与解析层                 │
│   TmdbApi                   │   │   HttpClient   OkHttp 单例    │
│   TvmazeApi                 │   │   CallAwait    协程桥接       │
│   dto/  各源原始 DTO         │   │   NetworkMonitor 网络监听     │
│   mapper/ MovieMapper 映射  │   │   NetworkResult 结果封装     │
└─────────────────────────────┘   └─────────────────────────────┘
```

### 三条核心设计约束

1. **UI 层不认识数据源**。两个接口字段名完全不同（`title`/`name`、`poster_path`/`image.medium`），差异全部收敛在 `MovieMapper` 里，`MovieItem` 是统一领域模型。换源不改 UI 一行代码。
2. **ViewModel 不碰网络细节**。它只调 Repository 拿 `RepositoryResult`，再翻译成 `UiState` 推给 UI。
3. **Repository 负责降级**。主源超时/异常/无数据 → 自动走备源 → 都失败才向 UI 抛错误。界面永远拿得到数据。

### 状态机：UiState

```kotlin
sealed class UiState<out T> {
    object Idle : UiState<Nothing>()
    object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Empty(val message: String) : UiState<Nothing>()
    data class Error(val message: String, val cause: Throwable? = null) : UiState<Nothing>()
}
```

用 sealed class 穷举所有页面状态，**杜绝「空数据被当成成功展示」的经典扣分点**。`when` 分支穷尽，编译器强制处理每一种状态。

---

## 四、目录结构

```
第四次大作业/
├── app/
│   ├── build.gradle.kts              依赖配置 + API Key 注入 + 测试镜像任务
│   ├── proguard-rules.pro            Gson DTO 混淆规则
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml   网络权限 + 两个 Activity 声明
│       │   ├── java/com/example/cineatlas/
│       │   │   ├── data/                            ★ 数据层
│       │   │   │   ├── model/
│       │   │   │   │   ├── MovieItem.kt            统一领域模型 + MovieDetail + DataSource
│       │   │   │   │   └── UiState.kt              sealed 状态封装
│       │   │   │   ├── remote/                      ★ 数据源层
│       │   │   │   │   ├── ApiConfig.kt             BaseURL / API Key / 图片地址拼接
│       │   │   │   │   ├── TmdbApi.kt               TMDB 请求封装
│       │   │   │   │   ├── TvmazeApi.kt             TVMaze 请求封装
│       │   │   │   │   └── dto/                     各源原始 DTO
│       │   │   │       ├── TmdbMovieDto.kt          列表响应 + 分页信息
│       │   │   │       ├── TmdbDetailDto.kt         详情响应 + 演职员
│       │   │   │       └── TvmazeShowDto.kt         剧集响应 + 嵌套结构
│       │   │   │   ├── mapper/
│       │   │   │   │   └── MovieMapper.kt           DTO → 领域模型，字段差异收敛点
│       │   │   │   └── repository/
│       │   │   │       └── MovieRepository.kt       ★ 多源调度 + 自动降级
│       │   │   ├── network/                         ★ 网络层
│       │   │   │   ├── HttpClient.kt                OkHttp 单例（超时/重试/日志拦截器）
│       │   │   │   ├── CallAwait.kt                 ★ OkHttp 回调 → suspend 桥接
│       │   │   │   ├── NetworkResult.kt             sealed 网络结果封装
│       │   │   │   └── NetworkMonitor.kt            网络连通性监听
│       │   │   ├── ui/                              ★ UI 层
│       │   │   │   ├── list/
│       │   │   │   │   ├── MovieListActivity.kt     列表页
│       │   │   │   │   ├── MovieListViewModel.kt    列表状态机
│       │   │   │   │   ├── MovieListViewModelFactory.kt
│       │   │   │   │   └── MovieAdapter.kt          ListAdapter + DiffUtil
│       │   │   │   ├── detail/
│       │   │   │   │   ├── MovieDetailActivity.kt   详情页
│       │   │   │   │   ├── MovieDetailViewModel.kt
│       │   │   │   │   └── MovieDetailViewModelFactory.kt
│       │   │   │   └── widget/
│       │   │   │       └── RatingView.kt           自绘星级控件
│       │   │   ├── di/
│       │   │   │   └── ServiceLocator.kt            轻量依赖装配（避免引入 Hilt）
│       │   │   └── util/
│       │   │       ├── ImageLoader.kt               Glide 封装（圆角+占位图）
│       │   │       ├── HtmlUtils.kt                 HTML 标签清洗
│       │   │       └── ViewExtensions.kt            UI 扩展函数
│       │   └── res/
│       │       ├── layout/          activity_movie_list / activity_movie_detail / item_movie
│       │       ├── values/          colors / strings / dimens / themes
│       │       ├── values-night/    深色模式配色
│       │       ├── drawable/        矢量图标 + 形状背景 + 占位图
│       │       ├── menu/            搜索 / 刷新 / 分类菜单
│       │       ├── mipmap-*/        启动图标（PNG 兜底 + 自适应图标）
│       │       └── xml/             备份规则
│       └── test/java/com/example/cineatlas/
│           ├── data/remote/GsonParsingTest.kt       Gson 解析测试（5 个）
│           ├── data/mapper/MovieMapperTest.kt       映射逻辑测试（8 个）
│           └── data/mapper/MovieIdPrefixTest.kt     数据源 ID 约定测试（5 个）
├── docs/
│   ├── 视频录制脚本.md                ★★ 录制前必读（逐字稿 + 代码位置速查）
│   └── TMDB_API申请填写指南.md       ★★ 申请 API Key 时逐字段照填
├── tools/
│   └── generate_launcher_icons.py    启动图标 PNG 生成脚本（纯标准库，无需 Pillow）
├── build.gradle.kts / settings.gradle.kts / gradle.properties
├── gradlew / gradlew.bat
└── local.properties                  含 TMDB_API_KEY 配置项（不提交版本库）
```

---

## 五、核心实现

### 5.1 OkHttp 回调桥接为协程

OkHttp 本身是回调式的，直接用会形成回调嵌套。本项目用 `suspendCancellableCoroutine` 把它桥接成挂起函数，业务层从此只写顺序代码：

```kotlin
suspend fun Call.await(): Response {
    return suspendCancellableCoroutine { continuation ->
        enqueue(object : Callback {
            override fun onResponse(call: Call, response: Response) {
                continuation.resume(response)
            }
            override fun onFailure(call: Call, e: IOException) {
                if (!continuation.isCancelled) {
                    continuation.resumeWithException(e)
                }
            }
        })
        continuation.invokeOnCancellation {
            runCatching { cancel() }
        }
    }
}
```

协程被取消时同步取消 OkHttp 请求，**避免「界面销毁后回调仍在写数据」的内存泄漏**。

### 5.2 网络请求在 IO 线程，解析失败不崩溃

```kotlin
private suspend fun getPage(path: String): NetworkResult<TmdbPageDto> =
    withContext(Dispatchers.IO) {
        when (val result = request(path)) {
            is NetworkResult.Failure -> result
            is NetworkResult.Success -> parse(result.data, TmdbPageDto::class.java)
        }
    }
```

`withContext(Dispatchers.IO)` 保证网络与 JSON 解析都在子线程，**绝不触发 `NetworkOnMainThreadException`**。

### 5.3 双数据源自动降级

```kotlin
suspend fun loadMovies(category: MovieCategory, page: Int): RepositoryResult<List<MovieItem>> {
    val tmdbResult = fetchFromTmdb(category, page)
    if (tmdbResult is RepositoryResult.Success) {
        return tmdbResult
    }
    return fetchFromTvmaze(category, page)
}
```

主源成功即返回；主源未配 Key / 超时 / 解析失败 / 返回空数据，都会自动落到备源。**界面上方会显示当前生效的数据来源**（TMDB / TVMaze），这一点在答辩时可以直接讲。

### 5.4 字段差异收敛在 Mapper

两个接口的字段名完全不同，统一在 `MovieMapper` 里翻译：

| 语义 | TMDB | TVMaze | 统一字段 |
|------|------|--------|---------|
| 片名 | `title` | `name` | `title` |
| 海报 | `poster_path` | `image.medium` | `posterUrl` |
| 评分 | `vote_average` | `rating.average` | `rating` |
| 上映 | `release_date` | `premiered` | `releaseDate` |
| 类型 | `genre_ids`（数字） | `genres`（字符串） | `genres` |
| 简介 | `overview`（纯文本） | `summary`（含 HTML） | `overview` |

TVMaze 的 `summary` 带 `<p><b>` 标签，由 `HtmlUtils.strip()` 清洗后再入库。

### 5.5 分页语义统一

TMDB 每页 20 条，TVMaze 每页 242 条。`MovieRepository` 统一按 **每页 20 条**对外输出，TVMaze 分支内部完成切片，UI 层无需感知差异。

### 5.6 搜索防抖与旧请求取消

```kotlin
searchTrigger.debounce(SEARCH_DEBOUNCE_MS).distinctUntilChanged().collect { keyword ->
    performSearch(keyword)
}
```

连续输入只在停止 350ms 后发一次请求；新搜索发起前 `searchJob?.cancel()` 取消上一次，**避免旧响应晚到覆盖新结果**。

### 5.7 列表增量刷新

```kotlin
private val DIFF_CALLBACK = object : DiffUtil.ItemCallback<MovieItem>() {
    override fun areItemsTheSame(oldItem: MovieItem, newItem: MovieItem) = oldItem.id == newItem.id
    override fun areContentsTheSame(oldItem: MovieItem, newItem: MovieItem) = oldItem == newItem
}
```

`ListAdapter` + `DiffUtil` 只重绘变化的条目，滚动无闪烁。

---

## 六、技术栈

| 项 | 版本 / 说明 |
|---|---|
| Gradle / AGP / Kotlin | 8.5 / 8.2.2 / 1.9.22 |
| compileSdk / targetSdk / minSdk | 34 / 34 / 24 |
| **网络** | OkHttp 4.12.0 + logging-interceptor 4.12.0 |
| **解析** | Gson 2.10.1 |
| **异步** | kotlinx-coroutines-android 1.7.1（协程 / suspend） |
| 图片加载 | Glide 4.16.0 |
| 生命周期 | lifecycle-viewmodel-ktx / runtime-ktx 2.6.1 |
| UI | material 1.11.0、appcompat 1.6.1、recyclerview 1.3.2、swiperefreshlayout 1.1.0、constraintlayout 2.1.4 |
| 视图绑定 | ViewBinding |
| 测试 | JUnit 4.13.2（18 个单元测试） |
| 无障碍 | 图片 contentDescription、按钮最小高度 ≥48dp |

---

## 七、如何运行

```bash
# 编译 Debug 包
./gradlew assembleDebug

# 运行单元测试
./gradlew testDebugUnitTest

# 安装到已连接设备
./gradlew installDebug

# 产物路径
# app/build/outputs/apk/debug/app-debug.apk
```

### Android Studio 打开

`File` → `Open` → 选择 `第四次大作业` 目录 → 等待 Gradle Sync → 连接设备点击 ▶️。

> **环境说明**
> 1. 项目路径含中文，`gradle.properties` 已设置 `android.overridePathCheck=true` 绕过 AGP 的非 ASCII 路径检查。
> 2. Windows 系统默认字符集为 GBK，而 Gradle 写给测试 JVM 的 argfile 是 UTF-8，导致**单元测试任务无法加载中文路径下的类**。已在 `app/build.gradle.kts` 中加入 `syncDebugTestClasspathMirror` 任务，把测试所需产物镜像到 `~/.cineatlas-testcp/`（纯 ASCII 路径）后再执行，规避该编码问题。
> 3. 未配置 `TMDB_API_KEY` 时自动使用 TVMaze 数据源，无需任何额外操作即可跑出数据。

---

## 八、代码质量与提分点

| 维度 | 具体做法 |
|------|---------|
| **架构分层** | `data(model/remote/mapper/repository)` + `network` + `ui(list/detail/widget)` + `di` + `util` 五层，依赖单向向下，无「上帝类」 |
| **多源降级** | Repository 层自动切换数据源，界面标注来源，是本项目最突出的架构亮点 |
| **领域模型统一** | `MovieItem` 屏蔽两源字段差异，换源零 UI 改动 |
| **状态管理完备** | `UiState` sealed class 穷举 5 种状态，UI 层 `when` 分支穷尽编译期检查 |
| **线程安全** | 网络与解析在 `Dispatchers.IO`；`viewModelScope` 随 ViewModel 销毁自动取消任务 |
| **内存泄漏防护** | 协程取消时同步取消 OkHttp 请求；单例持有 `applicationContext`；`repeatOnLifecycle` 自动解绑收集器 |
| **异常处理** | 网络超时 / 无网 / HTTP 4xx·5xx / JSON 解析异常 / 空数组 / 图片加载失败 / 评分字段为 null，全链路覆盖，不崩溃 |
| **状态保持** | 列表状态在 ViewModel，旋转屏幕不丢；详情页 `loaded` 标记避免重复请求 |
| **现代写法** | ViewBinding、`ListAdapter + DiffUtil`、`sealed class`、`when` 替代 if-else 链、扩展函数收敛样板代码、协程替代回调 |
| **禁止直接 new** | `by viewModels { MovieListViewModelFactory(...) }`，全工程无 ViewModel 直接构造 |
| **界面适配** | 深色模式（`values-night`）、横竖屏切换不崩、系统状态栏与导航栏配色统一、软键盘 `adjustResize` |
| **用户体验** | 下拉刷新、上拉分页、搜索防抖、加载骨架、空态插画、错误可重试、图片圆角与占位图、数据来源标识、点击防抖 |
| **无障碍** | 图片设置 `contentDescription`；可点击控件最小高度 ≥48dp；保留系统涟漪反馈 |
| **资源规范** | 颜色、尺寸、文案全部抽取到 `values/`，零硬编码；图标用 `<vector>` 绘制 |
| **可测试性** | 18 个单元测试覆盖 Gson 解析、Mapper 映射与数据源 ID 约定的正常值、空值、异常值三类场景 |
| **零注释** | 按要求全部代码不含注释，以清晰命名 + 分层结构 + README 表达意图 |

---

## 九、已知限制

1. **TVMaze 搜索不支持分页**：该接口一次性返回全部匹配结果，故降级到 TVMaze 的搜索只展示前 20 条，不提供「加载更多」。主源 TMDB 的搜索支持正常分页。
2. **TVMaze 无评分数据**：部分剧集 `rating.average` 为 `null`，此时界面显示「暂无评分」而非 `0.0`。
3. **单元测试需先执行镜像任务**：首次运行 `./gradlew testDebugUnitTest` 会自动同步产物到 `~/.cineatlas-testcp/`，属于一次性开销。
