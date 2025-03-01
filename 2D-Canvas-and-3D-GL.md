## 3D
### WebGL
* https://stephaneginier.com/
* https://helpx.adobe.com/animate/kb/unsupported-features-html5-canvas-webgl.html
* https://mrdoob.com/
* https://www.highcharts.com/blog/tutorials/highcharts-high-performance-boost-module/

### Unity
* https://docs.unity3d.com/Manual/class-VideoPlayer.html
* https://docs.unity3d.com/Manual/class-AudioSource.html

## 2D
### Roblox
* https://create.roblox.com/docs/reference/engine/classes/ScreenGui
* https://create.roblox.com/docs/reference/engine/classes/GuiBase2d

### Roku
* https://blog.roku.com/developer/2012/09/07/sprites-and-animations-using-the-2d-api
* https://blog.roku.com/developer/2012/09/15/colliding-sprites
* https://blog.roku.com/developer/2012/09/29/creating-custom-brightscript-uis-with-image-canvas

### Android
* https://developer.android.com/develop/ui/views/animations/drawable-animation
* https://developer.android.com/develop/ui/views/graphics/vector-drawable-resources
* https://developer.android.com/reference/android/graphics/Canvas.html
* https://developer.android.com/courses/advanced-training/toc

### Apache Royale
* https://royale.apache.org/asdoc/index.html#!org.apache.royale.createjs.core/UIBase
* https://royale.apache.org/asdoc/index.html#!org.apache.royale.core/WrappedSprite

## Installation

```
# Flash
[flash]
name = "Lightspark"
description = "An open-source Flash Player alternative."
commands = [
    "sudo apt-get update",
    "sudo apt-get install lightspark"
]

# Flex
[flex]
name = "Apache Flex SDK"
description = "An open-source software development kit for the development of cross-platform rich Internet applications."
java_install = [
    "sudo apt-get update",
    "sudo apt-get install default-jdk"
]
download_link = "https://flex.apache.org/download-binaries.html"
installation_steps = [
    "tar -xzf apache-flex-sdk.tar.gz",
    "sudo mv apache-flex-sdk /opt/"
]
environment_variables = [
    "echo 'export PATH=$PATH:/opt/apache-flex-sdk/bin' >> ~/.bashrc",
    "source ~/.bashrc"
]

# Apache Royale
[apache_royale]
name = "Apache Royale"
description = "A next-generation open-source compiler technology that generates JavaScript, ActionScript and MXML that can run in modern browsers and natively on iOS, Android, Windows, and Mac."
nodejs_install = [
    "sudo apt-get update",
    "sudo apt-get install nodejs npm"
]
installation_command = "npm install -g @apache-royale/royale-js"
project_creation = [
    "royale create my-royale-project",
    "cd my-royale-project",
    "royale build"
]
```