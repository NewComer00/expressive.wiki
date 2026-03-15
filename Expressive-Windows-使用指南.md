<p align="middle">
  <img src="https://github.com/user-attachments/assets/268b44d4-528d-481e-acfb-3f7da7261c80" width="75%" /> 
</p>

OpenUtau from https://github.com/keirokeer/OpenUtau-DiffSinger-Lunai  
Singer from https://github.com/yousa-ling-official-production/yousa-ling-diffsinger-v1

# 准备工作：OpenUtau
## 获取 OpenUtau Beta
Expressive 可为 OpenUtau 编辑器中的 DiffSinger 虚拟歌手生成表情曲线。只有 Beta 版本的 OpenUtau 支持 DiffSinger 声库，因此请首先前往 [OpenUtau Release](https://github.com/stakira/openutau/releases) 页面下载最新的 OpenUtau Beta 版本。

下载并安装完毕后，再按照 OpenUtau 官方提供的 [DiffSinger-support](https://github.com/stakira/OpenUtau/wiki/DiffSinger-support) 文档所述内容，下载 [nsf_hifigan vocoder](https://github.com/xunmengshe/OpenUtau/releases/download/0.0.0.0/nsf_hifigan.oudep) 依赖。运行 OpenUtau 应用程序后，直接将下载好的`nsf_hifigan.oudep`文件拖入 OpenUtau 应用窗口内，即可完成依赖安装。

## 配置 OpenUtau
在顶部工具栏`Tools`处的下拉框中，找到并点击最后一项`Preferences ...`，进入 OpenUtau 的`使用偏好`界面。在界面的左侧选择`Appearance`，然后在右侧的`Language`下拉框中将 OpenUtau 的界面语言改变为`中文`。

DiffSinger 技术对平台算力要求较高。如果当前平台拥有独立显卡，建议前往`使用偏好`界面的`渲染`栏目，将`机器学习运行器`修改为`directml`，再将下方的`GPU`设置为该独立显卡设备。关闭并重新打开当前 OpenUtau 应用程序，此改动即可生效。

其余部分可按个人偏好自行配置。

## 安装 DiffSinger 声库
网络上有许多大神制作的不同语言的 DiffSinger 声库，这里以[泠鸢yousa的Diffsinger模型v1版](https://github.com/yousa-ling-official-production/yousa-ling-diffsinger-v1)为例进行讲解。

进入该声库的 [Release](https://github.com/yousa-ling-official-production/yousa-ling-diffsinger-v1/releases) 页面，下载当前最新版本的 DiffSinger 声库`ZIP`压缩文件 [yousaV1.5.zip](https://github.com/yousa-ling-official-production/yousa-ling-diffsinger-v1/releases/download/v1.5/yousaV1.5.zip)。

下载完毕后，直接将该文件拖入 OpenUtau 应用窗口内，即可开始声库安装。安装时首先会弹出文本编码选择窗口，保持默认选项（日语编码`SHIFT-JIS`）或根据当前声库要求选择即可。最后，等待 OpenUtau 应用窗口最下方的进度条跑满，即安装成功。

DiffSinger 声库安装完毕后，用户可在轨道中选择该歌手，并在下拉框的`DiffSinger ...`选项里找到新歌手的名称。

在轨道中随意填写音符与歌词，按下空格后能正常渲染及发音，则声库安装成功。

# 准备工作：UVR
## 获取 UVR GUI
UVR 全称 [Ultimate Vocal Remover](https://ultimatevocalremover.com/)，是一个集成了深度学习算法的歌声处理软件，以出色地**分离人声与伴奏**闻名。

对于 Windows 用户来说，推荐安装功能最全的 Beta 版本（目前最新版本为`v5.6`） [UVR Roformer Version Full Install](https://github.com/Anjok07/ultimatevocalremovergui/releases/download/v5.6/UVR_1_15_25_22_30_BETA_full.exe)，并且**请务必遵循 Release 说明，**将其安装至`C`盘**，以保证应用稳定运行。

