# PELab

<p align="center">
  <img src="docs/assets/pelab-icon.png" alt="PELab 图标" width="128">
</p>

[English](README.md) | **简体中文** | [Français](README.fr.md)

## 项目简介

PELab（Penguito Effect Lab）是一个从零实现的 Android 相机与图片编辑项目，用于学习和演示移动端图形渲染。应用支持实时滤镜拍摄和本地图片导入，可在编辑后预览结果并保存到系统相册。

## 主要功能

### 1. 实时拍摄

<table>
  <tr><th align="center" nowrap>功能</th><th>说明</th></tr>
  <tr><td align="center" nowrap>前后摄像头切换</td><td>点击拍摄页的切换按钮，在前置和后置摄像头之间切换，实时查看取景画面。</td></tr>
  <tr><td align="center" nowrap>1～3 倍数字变焦</td><td>在预览画面上用双指张开或捏合，放大或缩小取景范围。</td></tr>
  <tr><td align="center" nowrap>点按对焦</td><td>轻点想要对焦的位置，画面会显示对焦圆环和曝光调节图标。</td></tr>
  <tr><td align="center" nowrap>曝光补偿</td><td>上下拖动对焦圆环旁的太阳图标，实时调亮或调暗画面。停止操作约 3 秒后，控件自动隐藏。</td></tr>
  <tr><td align="center" nowrap>拍照后继续编辑</td><td>按下快门后，将当前渲染画面生成照片，保留拍摄时应用的滤镜，并打开编辑页。</td></tr>
</table>

### 2. LUT 滤镜

<table>
  <tr><th align="center" nowrap>功能</th><th>说明</th></tr>
  <tr><td align="center" nowrap>滤镜选择</td><td>内置 5 款 LUT 滤镜，可在拍摄预览中实时切换。通过相册导入的图片也可以在编辑页应用滤镜。</td></tr>
  <tr><td align="center" nowrap>强度调节</td><td>拖动滑杆在 0～100 之间调节。0 显示滤镜前的画面，100 显示完整的滤镜效果。</td></tr>
  <tr><td align="center" nowrap>效果对比</td><td>按住对比按钮可临时查看滤镜前的画面，松开后恢复当前强度。</td></tr>
</table>

### 3. 图片调节

<table>
  <tr><th align="center" nowrap>功能</th><th>说明</th></tr>
  <tr><td align="center" nowrap>调光</td><td>调整亮度、对比度和曝光，也可以通过高光和暗部选项分别调整画面的亮区和暗区。</td></tr>
  <tr><td align="center" nowrap>调色</td><td>通过色温和色调改变画面的色彩倾向，通过饱和度和鲜艳度调整色彩浓淡。</td></tr>
  <tr><td align="center" nowrap>细节</td><td>添加颗粒质感，或用暗角压暗画面边缘。</td></tr>
  <tr><td align="center" nowrap>实时预览与对比</td><td>拖动滑杆即可看到变化。按住对比按钮可暂时恢复当前分类的默认效果，松开后恢复设置。</td></tr>
</table>

### 4. 固定比例裁剪

<table>
  <tr><th align="center" nowrap>功能</th><th>说明</th></tr>
  <tr><td align="center" nowrap>画幅选择</td><td>支持原画幅、1:1、4:3、3:4、16:9 和 9:16。</td></tr>
  <tr><td align="center" nowrap>构图调整</td><td>借助三分网格定位主体。拖动框内区域可以移动裁剪框，拖动四角可以等比例缩放。</td></tr>
  <tr><td align="center" nowrap>裁剪预览</td><td>进入保存预览时应用裁剪。返回编辑页后，裁剪框的位置和大小会保留。</td></tr>
</table>

### 5. 导入与保存

<table>
  <tr><th align="center" nowrap>功能</th><th>说明</th></tr>
  <tr><td align="center" nowrap>导入本地图片</td><td>通过系统图片选择器选取一张图片，直接进入编辑页。</td></tr>
  <tr><td align="center" nowrap>预览并保存</td><td>编辑完成后先查看最终效果，确认后以 JPEG 保存到系统相册。</td></tr>
</table>

## 工程架构

<p align="center">
  <img src="docs/assets/pelab-architecture.svg" alt="PELab 工程架构与模块依赖">
</p>

箭头指向被依赖的模块。相机模块到 SDK 的虚线表示它复用了 SDK 的预览规格定义。

<table>
  <tr><th align="center" nowrap>模块</th><th>主要职责</th></tr>
  <tr><td align="center" nowrap><a href="app/">app</a></td><td>提供首页、拍摄与导入入口，打包内置素材。</td></tr>
  <tr><td align="center" nowrap><a href="render-ui/">render-ui</a></td><td>使用 Kotlin 和 XML 实现拍摄、编辑和保存预览页面，管理 <code>Surface</code> 生命周期并协调各模块。</td></tr>
  <tr><td align="center" nowrap><a href="render-core-permission/">render-core-permission</a></td><td>检查和申请权限，处理授权结果。</td></tr>
  <tr><td align="center" nowrap><a href="render-core-material/">render-core-material</a></td><td>加载滤镜与编辑项配置，处理图片导入和相册保存。</td></tr>
  <tr><td align="center" nowrap><a href="render-core-camera/">render-core-camera</a></td><td>管理 Camera2 设备与预览会话，执行镜头切换、缩放、对焦和曝光控制。</td></tr>
  <tr><td align="center" nowrap><a href="render-sdk/">render-sdk</a></td><td>通过 Java <code>RenderEngine</code> 提供接口，在专用渲染线程上经 JNI 调用 C++ 渲染实现。原生层通过 EGL 管理渲染上下文和输出表面，使用 OpenGL ES 3.0 处理纹理。</td></tr>
</table>

拍摄页将 `RenderEngine` 创建的输入 `Surface` 交给 Camera2，相机帧经过渲染后显示在页面的 `SurfaceView`。拍摄手势更新 Camera2 的预览请求，滤镜滑杆则把强度传给 `RenderEngine`。编辑页以静态图片作为输入，同样通过 `RenderEngine` 更新图片调节与滤镜参数。

### 渲染流程

<p align="center">
  <img src="docs/assets/pelab-render-flow.svg" alt="PELab 渲染流程、滤镜旁路与输出路径">
</p>

<table>
  <tr><th align="center" nowrap>阶段</th><th>说明</th></tr>
  <tr><td align="center" nowrap>输入归一化</td><td>相机帧通过 <code>SurfaceTexture</code> 进入 <code>OES Input Pass</code>，静态图片通过 2D 纹理进入 <code>Bitmap Input Pass</code>。两路输入都转换为 RGBA 纹理。</td></tr>
  <tr><td align="center" nowrap>图像调节</td><td><code>Image Pass</code> 根据编辑参数实时处理调光、调色和细节效果。</td></tr>
  <tr><td align="center" nowrap>LUT 滤镜</td><td>选中滤镜且强度大于 0 时，<code>Filter Pass</code> 按强度混合当前画面与 LUT 映射结果。其余情况下，图像调节的结果直接进入输出阶段。</td></tr>
  <tr><td align="center" nowrap>屏幕预览</td><td><code>Output Pass</code> 将最终纹理绘制到 <code>SurfaceView</code>。</td></tr>
  <tr><td align="center" nowrap>拍照与导出</td><td>SDK 按需读回最终纹理并编码为 JPEG。编辑页在进入保存预览时应用裁剪。</td></tr>
</table>

## 本地构建

使用 JDK 17，并通过 Android Studio 的 SDK Manager 安装 Android SDK 36.1、NDK 29.0.14206865 和 CMake 3.22.1。在仓库根目录执行：

```bash
./gradlew :app:assembleDebug
```

生成的 Debug APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。最低系统版本为 Android 8.0（API 26），APK 包含 `arm64-v8a`、`armeabi-v7a` 和 `x86_64` 的原生库。

### 工具链版本

<table>
  <tr><th align="center" nowrap>组件</th><th>版本</th></tr>
  <tr><td align="center" nowrap>JDK / JVM target</td><td>17</td></tr>
  <tr><td align="center" nowrap>Android Gradle Plugin</td><td>9.2.1</td></tr>
  <tr><td align="center" nowrap>Gradle Wrapper</td><td>9.4.1</td></tr>
  <tr><td align="center" nowrap>Kotlin</td><td>AGP 内置 Kotlin 2.3.10</td></tr>
  <tr><td align="center" nowrap>compileSdk</td><td>Android 36.1</td></tr>
  <tr><td align="center" nowrap>targetSdk / minSdk</td><td>36 / 26</td></tr>
  <tr><td align="center" nowrap>NDK</td><td>29.0.14206865</td></tr>
  <tr><td align="center" nowrap>CMake</td><td>3.22.1</td></tr>
</table>

## 当前开发进度

### 1.0

- PELab 首个正式版本，支持从实时拍摄或本地图片导入，到编辑、裁剪、预览和保存的完整流程。

### 0.8

- 修复问题并扩展当前应用支持的能力。

#### 0.8.1

- 在 `render-ui` 和 `render-core-camera` 中扩展了拍摄页手势交互的功能；
- 实现了 1 - 3 倍双指缩放与点击对焦的能力和 UI 组件。

#### 0.8.2

- 在 `render-ui` 中新增原画幅、1:1、4:3、3:4、16:9 和 9:16 六种固定比例裁剪；
- 实现裁剪遮罩、三分网格及可移动和等比例缩放的裁剪框。

#### 0.8.3

- 在拍摄页和编辑页新增 0 - 100 的滤镜强度调节。

### 0.7

- 完善调光、调色和细节等图片编辑能力。

#### 0.7.1

- 打通全部图片参数从 Java SDK 到 JNI、Native Renderer 和 Image Pass 的传递链路。

#### 0.7.2

- 在 `render-sdk` 中实现亮度、对比度、曝光、高光和暗部调节。

#### 0.7.3

- 在 `render-sdk` 中实现色温、色调、饱和度和鲜艳度调节。

#### 0.7.4

- 在 `render-sdk` 中实现颗粒和暗角调节。

#### 0.7.5

- 在 `render-ui` 中接入图片调节接口，打通所有的编辑参数调节链路。

### 0.6

- 完成主页、拍摄页、编辑页和保存预览页的基本 UI。

#### 0.6.1

- 在 `render-ui` 中统一页面间的图片来源和路径数据契约。

#### 0.6.2

- 在 `render-ui` 中新增通用面板UI，作为应用中基本面板组件。

#### 0.6.3

- 在 `app` 中重构了主页的UI设计。

#### 0.6.4

- 在 `render-ui` 中重构了拍摄页的UI设计。

#### 0.6.5

- 在 `render-ui` 中重构了编辑页的 UI 设计；
- 在 `render-core-material` 中新增统一的素材配置解析；
- 重构通用面板的结构，兼容新的功能需求。

#### 0.6.6

- 在 `render-ui` 中重构了保存预览页的 UI 设计。

#### 0.6.7

- 统一 `app` 和 `render-ui` 的深蓝主题颜色资源，并补充英语、简体中文和法语字符串。

### 0.5

- 增加拍照、图片导入和保存相册功能。

#### 0.5.1

- 在 `render-sdk` 中新增读取当前渲染结果并编码为 JPEG 的功能。

#### 0.5.2

- 在 render-ui 中新增拍照功能，并通过跳转编辑页实现预览效果。

#### 0.5.3

- 在 `render-ui` 中新增系统单图片选择功能。

#### 0.5.4

- 在 `render-core-material` 中完成本地图片导入，并处理图片方向和尺寸。

#### 0.5.5

- 在 `render-sdk` 中完成图片输入纹理的渲染链路；
- 在 `render-sdk` 中重构出相机和图片两种渲染模式，并统一共用的后处理链路。

#### 0.5.6

- 在 `render-core-material` 中新增保存图片的功能。

### 0.4

- 增加设置 LUT 滤镜功能。

#### 0.4.1

- 在 `render-core-material` 中新增滤镜素材模型和模型加载拷贝的方法。

#### 0.4.2

- 在 `render-sdk` 中新增 `setFilter()`方法。

#### 0.4.3

- 在 `render-sdk` 中完成 LUT Bitmap 的解码和 GLES 2D Texture 上传。

#### 0.4.4

- 在 `render-sdk` 中实现 Filter Pass 的渲染链路。

#### 0.4.5

- 重构 Native Renderer，将图像调节和滤镜功能拆分为独立 Pass。
- 在 recorder UI 中完成 LUT 滤镜功能链路的测试。

### 0.3

- 增加基础图片参数调节功能，并实现 3-Pass 渲染链路。

#### 0.3.1

- 在 `render-sdk` 中新增 `ImageParams`。

#### 0.3.2

- 在 `render-sdk` 中打通图片参数从业务层配置和更新的链路。

#### 0.3.3

- 在 `render-sdk` 中完成 OES -> 归一化 buffer -> 图像调节 buffer -> `SurfaceView` 的 3-Pass 渲染链路。

#### 0.3.4

- 在 `render-sdk` 的 Adjustment Shader 中实现亮度调节。

#### 0.3.5

- 在 `render-sdk` 的 Adjustment Shader 中实现基础色温调节。

#### 0.3.6

- 在 Capture 页面新增亮度和色温的实时调节 UI。

### 0.2

- 跑通基础相机渲染链路。

#### 0.2.1

- 在 `render-core-permission` 中集中实现相机权限检查、请求和结果解析；
- 新增 `CaptureActivity`，验证相机权限门禁和基础页面生命周期。

#### 0.2.2

- 在 `render-core-camera` 中新增 Camera2 创建之前设备的检测；
- ~~新增 `CameraErrorListener`，将相机访问、权限、设备检测及配置错误回调给业务层。~~

#### 0.2.3

- 在 `render-core-camera` 中新增 `Camera2Manager`，创建并维护 `CameraDevice` 和 `CaptureSession`的生命周期；

#### 0.2.4

- 在 `render-sdk` 中新增 `RenderEngine` 的初始化方法，实现GL环境的创建和释放。

#### 0.2.5

- 在 `render-sdk` 中新增 GL 渲染实现，完成 `Camera2` 到 `SurfaceView` 的预览链路。

#### 0.2.6

- 在 Capture 页面支持前后摄切换，并显示每帧耗时和当前帧率。

#### 0.2.7

- 固定预览分辨率为 1280×720 和 1920×1080 可选。

#### 0.2.8

- 在 `render-sdk` 中新增固定竖屏规格对应的 RGBA 纹理与帧缓冲。

#### 0.2.9

- 在 `render-sdk` 中完成 OES -> RGBA 帧缓冲 -> `SurfaceView` 的 2 Pass 渲染链路。

### 0.1

- 完成项目基础架构的搭建和模块划分。

#### 0.1.1

- 搭建 Android 工程并确定工具链版本；
- applicationId：`com.penguito.effectlab`；
- 最低系统版本：Android 8.0（API 26）。

#### 0.1.2

- 完成 Android 工程的模块划分；
- 新增 `render-ui`、`render-core-camera`、`render-core-permission`、`render-core-material` 和 `render-sdk` Android Library 模块。

#### 0.1.3

- 验证从 Java → JNI → C++ 的最小调用链路。
- 在 `render-sdk` 中新增 `RenderEngine` Java SDK 入口，并加载 `libpelab_sdk.so`；
