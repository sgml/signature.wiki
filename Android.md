+metacritic +android site:en.wikipedia.org +ios -film -office -playstation -ds -psp -vita -3ds -xbox -windows -dreamcast

## Backup
| Service               | Platform     | Features                                              | Company ID |
|-----------------------|-------------|------------------------------------------------------|------------|
| **Google Backup**     | Android      | Automatically backs up SMS to Google Drive          | com.google.android.gms.backup |
| **SMS Backup & Restore** | Android  | Saves SMS to Google Drive, Dropbox, or OneDrive     | com.riteshsahu.SMSBackupRestore |
| **SMS Drive | Cloud Sync** | Android | Syncs SMS across multiple devices with cloud storage | com.smsdrive.cloudsync |

## Sync
| App Name     | Description                                                                 | Available On | License | GitHub URL |
|--------------|------------------------------------------------------------------------------|--------------|---------|------------|
| Easer        | Event-driven automation with triggers, conditions, and operations            | F-Droid      | GPLv3   | [github.com/renyuneyun/easer](https://github.com/renyuneyun/easer) |
| Automation   | Lightweight rule-based automation (e.g., mute at work)                       | F-Droid      | GPLv3   | [github.com/derekbrameyer/MacroDroid](https://github.com/derekbrameyer/MacroDroid) *(Note: unrelated project name)* |
| TapTap       | Gesture-based automation (e.g., double-tap back of device)                   | F-Droid      | MIT     | [github.com/KieronQuinn/TapTap](https://github.com/KieronQuinn/TapTap) |
| E-Robot      | Advanced macro-based automation with plugin support                          | Aptoide      | Unknown | [github.com/erobotkh](https://github.com/erobotkh) *(Unofficial repo)* |


## Automation
| Feature | Steps | Notes |
|---------|-------|-------|
| **Google Assistant for Power Control** | 1. Install or update Google Assistant from the Play Store.<br>2. Open *Settings > Google > Assistant*.<br>3. Enable "Hey Google" voice activation.<br>4. Say **"Hey Google, restart my phone"** or **"Turn off my phone"**.<br>5. If unsupported, use automation tools like Tasker. | Some devices may block direct power control via Assistant due to security restrictions. |
| **Good Lock (Routines+) for Power Menu Shortcut** | 1. Install Good Lock from the Galaxy Store.<br>2. Open Good Lock and install the **Routines+** module.<br>3. Launch Routines+ and select "Button Action.".<br>4. Choose **"Side Key Long Press"** and map it to open the power menu.<br>5. Save settings and test by long-pressing the Side Key. | Requires Good Lock, which may not be available in all regions. Alternative: Use Bixby Routines for automation. |


### Routines
```
bixby_routine:
  name: "Daily Phone Restart"
  trigger:
    type: "time"
    schedule:
      days: ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
      time: "03:00 AM"
  action:
    - type: "bixby_voice"
      command: "Restart the phone"
  alternatives:
    auto_optimization:
      location: "Settings > Battery & Device Care > Auto Optimization"
      enable_scheduled_restart: true
```

## Proxy Browser Apps

| Browser                                    | Platforms               | Key Features                                                                                                                      |
|--------------------------------------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Opera Mini**                             | iOS, Android            | Uses proxy servers for data compression, offers ad blocking, and supports offline reading, ensuring efficient mobile browsing.     |
| **Puffin Browser**                         | iOS, Android            | Offloads intensive processing to cloud-based proxy servers, enabling fast page rendering and data saving even on slower networks.   |
| **UC Browser**                             | Primarily Android*      | Employs integrated data compression proxy technology for faster load times, though its iOS availability and update frequency may vary.|
| **Private Browser / Phoenix Browser + Proxy VPN** | iOS, Android (varies)   | Combines built-in proxy/VPN features for enhanced privacy and secure anonymous browsing, ideal for users requiring IP masking.      |

## Code
```
// MainActivity.kt
package com.example.sshpushdemo

import android.net.Uri
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.jcraft.jsch.ChannelExec
import com.jcraft.jsch.JSch
import com.jcraft.jsch.Session
import java.io.BufferedReader
import java.io.InputStreamReader

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Set the layout for the activity.
        setContentView(R.layout.activity_main)

        // Default Git repository path used if no mailto event is detected.
        var gitRepoPath = "/remote/path/to/git/repo"

        // Check if the incoming intent contains a URI.
        intent.data?.let { uri ->
            // Check if the URI scheme is "mailto"
            if (uri.scheme.equals("mailto", ignoreCase = true)) {
                // **Important Limitation Note:**
                // The mailto protocol is designed to handle email addresses with optional parameters like subject and body.
                // Using it to pass a Git repository name is unconventional and has several limitations:
                //   - **Limited Structure:** A standard mailto URI is generally just an email address. It lacks the structure
                //     needed to specify file paths or repository details reliably.
                //   - **Encoding Issues:** Special characters and encoding in email addresses or extra parameters may be misinterpreted.
                //   - **Non-Standard Usage:** Relying on mailto in this way may lead to compatibility issues with components expecting standard mailto behavior.
                //   - **Ambiguity:** The scheme-specific part may contain additional unwanted query parameters (subject, cc, etc.),
                //     potentially complicating the extraction of a pure repo path.
                //
                // In this example, the scheme-specific part of the mailto URI is used as the repository name.
                gitRepoPath = uri.schemeSpecificPart
            }
        }

        // Log the chosen repository path for debugging purposes.
        println("Using Git repository path: $gitRepoPath")

        // Launch the SSH Git-push routine on a background thread.
        Thread {
            // Change these parameter values as needed.
            pushFileOverSSH(
                host = "your.remote.host",
                port = 22,
                username = "your_username",
                privateKeyPath = "/path/to/your/private_key",
                fileName = "target_file.txt",
                gitRepoPath = gitRepoPath
            )
        }.start()
    }
}

/**
 * Opens an SSH connection to a remote host, finds a given file within a Git repository,
 * and then executes Git commands ("git add", "git commit", and "git push") to push the file.
 *
 * @param host The remote SSH host.
 * @param port The SSH port (default is 22).
 * @param username The SSH username.
 * @param privateKeyPath The file system path to your SSH private key on Android.
 * @param fileName The name of the file to search for.
 * @param gitRepoPath The absolute path to the Git repository on the remote host,
 *                    or the repository name parsed from a "mailto:" URI.
 */
fun pushFileOverSSH(
    host: String,
    port: Int = 22,
    username: String,
    privateKeyPath: String,
    fileName: String,
    gitRepoPath: String
) {
    try {
        val jsch = JSch()
        // Add your SSH private key for authentication.
        jsch.addIdentity(privateKeyPath)

        // Open an SSH session with the provided host and credentials.
        val session: Session = jsch.getSession(username, host, port)
        // Disable strict host key checking for simplicity (not recommended for production).
        session.setConfig("StrictHostKeyChecking", "no")
        session.connect(30000) // Connection timeout set to 30 seconds

        // --- Step 1: Find the file in the repository ---
        // Use a 'find' command to search for the specified file at the root of the Git repository.
        val findCmd = "find $gitRepoPath -maxdepth 1 -type f -name '$fileName'"
        val findOutput = executeCommand(session, findCmd)
        println("Find command output: \n$findOutput")

        if (findOutput.isNotBlank()) {
            // --- Step 2: Execute Git commands to push the file ---
            // Navigate to the Git repository and perform git add, commit, and push operations.
            val gitCommands = """
                cd $gitRepoPath && 
                git add $fileName && 
                git commit -m 'Automated commit of $fileName' && 
                git push
            """.trimIndent()
            val gitOutput = executeCommand(session, gitCommands)
            println("Git commands output: \n$gitOutput")
        } else {
            println("File '$fileName' not found in repository path '$gitRepoPath'.")
        }

        // Disconnect the session once the commands have been executed.
        session.disconnect()
    } catch (e: Exception) {
        e.printStackTrace()
    }
}

/**
 * Executes a command via an SSH exec channel and returns its output.
 *
 * @param session The connected SSH session.
 * @param command The command to execute.
 * @return The output of the command execution as a String.
 */
fun executeCommand(session: Session, command: String): String {
    val channel = session.openChannel("exec") as ChannelExec
    channel.setCommand(command)
    channel.inputStream = null
    val input = channel.inputStream
    channel.connect()

    // Read the output of the command.
    val reader = BufferedReader(InputStreamReader(input))
    val output = StringBuilder()
    reader.forEachLine { output.append(it).append("\n") }

    channel.disconnect()
    return output.toString().trim()
}
```

## Fundamentals
* https://developer.android.com/guide/components/fundamentals
* https://www.dummies.com/article/technology/programming-web-design/app-development/android-application-development-for-dummies-all-in-one-cheat-sheet-208040/
* https://developer.android.com/guide/topics/resources/providing-resources

## T-Mobile
* https://www.t-mobile.com/support/plans-features/consumer-versus-non-consumer-text-messaging
* https://community.t-mobile.com/accounts-services-4/attmomail-net-forwarding-via-gmail-46637
* https://www.t-mobile.com/support/devices/device-troubleshooting/messaging-and-email-troubleshooting

### RCS
* https://www.android.com/google-messages/
* https://www.android.com/get-the-message/

## Workflow
* Screen->Data Viewer->Button->Control->Next Screen
* Screen->Screen->Data Viewer

## Toolchain
* https://cs.android.com/android
* https://developer.android.com/tools/apksigner
* https://developer.android.com/build/building-cmdline
* https://developer.android.com/tools/releases/build-tools
* https://developer.android.com/tools/bundletool
* https://developer.android.com/guide/app-bundle/code-transparency
* https://support.google.com/googleplay/android-developer/answer/9844679?hl=en
* https://developer.android.com/guide/playcore
* https://developer.android.com/studio/debug/apk-analyzer

## Sideload Kindle
* https://www.howtogeek.com/232726/how-to-install-the-google-play-store-on-your-amazon-fire-tablet/
* https://www.androidpolice.com/install-play-store-amazon-fire-tablet/

## Sample Projects
* https://developer.android.com/develop/ui/views/layout/cardview
* https://www.digitalocean.com/community/tutorials/android-sqlite-database-example-tutorial
* https://www.androidauthority.com/simple-rss-reader-full-tutorial-733245/
* https://www.javatpoint.com/android-rss-feed-reader
* https://www.digitalocean.com/community/tutorials/android-webview-example-tutorial

## Products
* https://www.gamespot.com/gallery/the-14-best-games-developed-by-only-one-person/2900-2172/#15

## Core APIs
* URL Shortener: Forms
* RSS Reader: XML
* Calculator: Math
* Clock: Dates and Times + Canvas (https://developer.android.com/reference/android/graphics/Canvas)
* Flash Cards: https://github.com/azizkayumov/Flashcard-Maker-Android
* Clipboard Manager: https://github.com/jolsondc/Clipboard-manager-android-jetpack

## Reference Apps
* https://play.google.com/store/apps/collection/cluster?clp=igM4ChkKEzU3MDAzMTM2MTg3ODYxNzc3MDUQCBgDEhkKEzU3MDAzMTM2MTg3ODYxNzc3MDUQCBgDGAA%3D:S:ANO1ljLC8CY&gsr=CjuKAzgKGQoTNTcwMDMxMzYxODc4NjE3NzcwNRAIGAMSGQoTNTcwMDMxMzYxODc4NjE3NzcwNRAIGAMYAA%3D%3D:S:ANO1ljKF24s

* MHL Checker HDMI Compatibility
* https://play.google.com/store/apps/collection/promotion_30022cc_popular_characters?hl=en_US
* https://play.google.com/store/apps/details?id=com.proballers.android&hl=en_US&gl=US
* https://play.google.com/store/apps/details?id=com.nintendo.zaca&hl=en_US&gl=US
* https://play.google.com/store/apps/dev?id=7762845321682112954
* https://play.google.com/store/apps/developer?id=RARLAB+%28published+by+win.rar+GmbH%29
* https://play.google.com/store/apps/developer?id=DDP+YOGA+INC
* [Sound Wave](https://play.google.com/store/apps/details?id=com.synaptik.soundwave)
* https://appmirror.net

## Free
909

Aesop's Fables

Afroverbs

Assembly 8086

Drum Machine

JSRun

JSLint

JSON Visualizer

Mini C#

MuPDF Viewer

Permissions Friendly Apps

Regexpal

Tao Te Ching+

Text Fairy

Tower of Hanoi

VuDroid

bookymcbookface

Obsqr

FREE Browser

## On-Device Machine Learning / EdgeML
* https://developers.google.com/learn/topics/on-device-ml
* https://developer.android.com/ml
* https://www.oreilly.com/library/view/ai-and-machine/9781098101732/
* https://www.youtube.com/watch?v=Zg0t3f90n6Q

## Permissions
* https://support.google.com/googleplay/answer/6014972?p=app_permissions&rd=1
* https://support.google.com/chromebook/answer/1059252

## Command Line Compilation
* https://kotlinlang.org/docs/command-line.html#homebrew

* https://github.com/JetBrains/kotlin/blob/master/compiler/cli/bin/kotlinc

* https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/RaspberryPiFX/raspberryfx.html

* https://help.adobe.com/en_US/air/build/WSfffb011ac560372f2012b5a4128cca83a39-8000.html

## Virtualization

https://www.androidauthority.com/install-android-pc-668643/

https://visualgdb.com/tutorials/android/virtualbox/

https://linuxhint.com/install_android_virtualbox/

## Async Co-Routines / Flows

https://code.cash.app/rx-to-coroutines-concepts-cold-flows

https://blog.jetbrains.com/kotlin/2021/05/kotlin-coroutines-1-5-0-released/

https://developer.android.com/codelabs/kotlin-coroutines

https://kotlinlang.org/docs/flow.html

## Vanity Apps

https://www.pdftron.com/blog/mobile/how-to-build-a-pdf-viewer-react-native/

https://reactnativeexample.com/tag/calendars/

https://docs.expo.io/versions/latest/sdk/sms/

https://reactnativeexample.com/tag/calculator/

## Keyboard/Developer Apps

https://android.stackexchange.com/questions/1054/is-there-a-way-to-use-userscripts-greasemonkey-scripts-on-the-android-browser

https://bergie.iki.fi/blog/working-on-android-2017/

https://www.quora.com/How-can-I-easily-create-an-Android-app-for-free-without-coding-and-Java-skills

https://hackernoon.com/code-a-react-website-on-your-android-smartphone-or-tablet-like-you-never-imagined-3e56c534f6e7

https://www.guidingtech.com/19202/hide-on-screen-keyboard-android-external/

https://www.androidauthority.com/best-video-editor-apps-android-716248/

## Samsung

https://www.samsung.com/us/support/answer/ANS00043937/

https://www.samsung.com/us/support/answer/ANS00083982/

## USB File Transfer

https://chromereleases.googleblog.com/2014/10/stable-channel-update-for-chrome-os.html

https://support.microsoft.com/en-us/help/4027134/windows-10-import-photos-and-videos-from-phone-to-pc

https://support.google.com/android/answer/9064445

http://eguides.sprint.com/support/eguides/samsunggalaxys8s8plus/content/samsung_galaxy_s8_s8_plus_ug/transfer_files_between_your_phone_and_a_computer.html

https://www.android.com/results/?q=transfer

## Database CRUD Apps

https://play.google.com/store/apps/developer?id=Codecheck+AG

https://play.google.com/store/apps/developer?id=Avni&hl=en_US

## Porting to Kotlin
* https://discuss.kotlinlang.org/t/fun-with-kotlin-extensions-kotlin-examples-from-solr-undertow-with-typesafe-config-undertow-io/475
* https://arxiv.org/pdf/2003.12730.pdf
* https://github.com/fbsamples/kotlin_ast_tools
* https://www.headspin.io/blog/converting-java-tests-to-kotlin
* https://paranoidmonoid.github.io/articles/Kotlin%20and%20friends/Migrating%20your%20tests%20to%20Kotlin
* https://resources.jetbrains.com/storage/products/kotlinconf2018/slides/4_Best%20Practices%20for%20Unit%20Testing%20in%20Kotlin.pdf

## Machinery Integration
```
john_deere_hardware:
  - name: "John Deere G5 Display"
    description: "Advanced displays using an Android-based operating system to provide a user-friendly interface for managing various farming operations, including precision guidance, data collection, and machine control."
    url: "https://www.deere.com/en/technology-products/precision-ag-technology/g5-displays/"
  
  - name: "John Deere StarFire™ 7000/7500 Receivers"
    description: "Receivers using Android-based systems to provide high-accuracy GPS guidance and positioning for agricultural equipment."
    url: "https://www.deere.com/en/technology-products/precision-ag-technology/guidance/starfire-7000-7500-receivers/"
  
  - name: "John Deere CommandCenter™"
    description: "System integrated into John Deere tractors and combines, using an Android-based interface to manage machine settings, monitor performance, and control various functions."
    url: "https://www.deere.com/en/technology-products/precision-ag-technology/displays/commandcenter/"
  
  - name: "John Deere Gen 4 CommandCenter™"
    description: "Display system using an Android-based OS to provide a seamless user experience for managing machine operations, precision agriculture tasks, and data collection."
    url: "https://www.deere.com/en/technology-products/precision-ag-technology/displays/gen-4-commandcenter/"
```

## Reverse Engineering

https://reverseengineering.stackexchange.com/questions/12393/reverse-engineering-android-vendor-system-apps

https://reverseengineering.stackexchange.com/questions/15904/can-apk-files-have-protection-against-being-debugged/16002#16002

https://reverseengineering.stackexchange.com/questions/18851/does-android-apk-contain-game-mechanics/18852#18852

## Editors

https://langserver.org/

https://medium.com/@agavatar/programming-with-kotlin-in-visual-studio-code-1d745d6b4ad1

https://visualstudiomagazine.com/Blogs/Data-Driver/2017/10/kotlin-visual-studio.aspx

## Emulators

https://www.apkonline.net/filemanagerandroidonlineemulator.php?username=1746250


## Code Review

https://medium.com/@adityanandardhane/github-copilot-for-android-developers-76f0df28b9f2

## Theme Hospital APK 

http://www.armedpineapple.co.uk/2012/02/running-theme-hospital-on-android-with-corsixth/

https://github.com/alanwoolley/CorsixTH-Android

## Reviews

https://whatoplay.com/android/free/beat-em-up/

## Terminology

* https://www.chegg.com/flashcards/android-10cf4362-a285-4976-9fd1-bc13d5d3e6df/deck?trackid=e6dbca9323f6&strackid=fc953a717a69

* https://www.cs.dartmouth.edu/~sergey/cs65/cheatsheets/Common-Android-Views-Cheat-Sheet.pdf

* https://kotlinlang.org/docs/kotlin-reference.pdf

## Code

https://help.salesforce.com/articleView?id=000333297&type=1&mode=1

https://help.salesforce.com/articleView?id=000317627&type=1&mode=1

https://hackernoon.com/making-the-most-of-flutter-from-basics-to-customization-433171581d01?gi=6af18eb8bee7

https://www.tutorialspoint.com/android/android_resources.htm

https://code.tutsplus.com/tutorials/how-to-localize-an-android-application--cms-22154

https://www.c-sharpcorner.com/UploadFile/0e8478/supporting-different-languages-layouts-in-an-android-appli/

https://gurubox.org/2018/10/29/how-can-i-create-a-free-android-apps-without-coding-skills/

https://developer.android.com/reference/android/R.styleable#lfields

https://developer.chrome.com/multidevice/android/intents

https://developer.android.com/guide/components/intents-common

https://moz.com/blog/how-to-get-your-app-content-indexed-by-google

https://techcrunch.com/2016/03/05/mit-spin-out-thunkable-hopes-its-drag-and-drop-app-builder-can-be-a-money-spinner-too/

https://www.edsurge.com/news/2018-06-05-thunkable-launches-cross-platform-app-maker-that-lets-kids-drag-drop-and-build

https://www.wikihow.tech/Use-Google-Translate-Android-App-As-OCR

http://appinventor.mit.edu/explore/ai2/setup.html

http://www.android-ide.com/tutorial_androidapp.html

https://visualstudio.microsoft.com/vs/msft-android-emulator/

https://en.wikipedia.org/wiki/List_of_free_and_open-source_Android_applications

https://en.wikipedia.org/wiki/Carrier_IQ

http://barbra-coco.dyndns.org/student/Gradle%20in%20Action.pdf

http://www.vogella.com/tutorials/Gradle/article.html

https://medium.com/cirruslabs/mastering-gradle-caching-and-incremental-builds-37eb1af7fcde

https://leanpub.com/gradle-goodness-notebook/read

https://vertx.io/blog/tcp-client-using-eclipse-vert-x-kotlin-and-gradle-build/

http://www.alexmedearis.com/junit-mockito-powermock-eclipse/

https://www.gamespot.com/new-games/best-android-games/

https://www.androidpit.com/new-android-games

https://www.gamespace.com/category/all-games/android/

https://www.reddit.com/r/patientgamers/comments/4qjdcn/what_older_games_have_great_ports_on_mobile/

https://en.wikipedia.org/wiki/List_of_Android_games

https://www.malavida.com/en/soft/cuphead-mobile/android/

https://f-droid.org/en/packages/email.schaal.ocreader/

## Android for MXML Devs

### Adobe StyleManager to Android Theming

| **Adobe StyleManager**                                                                              | **Android Theming**                                                                                                  |
|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [Global style management](https://stackoverflow.com/questions/2398760/flex-4-stylemanager-getstylemanager) | [Global Themes](https://stackoverflow.com/questions/31513213/complete-list-of-material-color-theming-attributes) apply globally across the application |
| [Component-level styling](https://stackoverflow.com/questions/26422390/font-loaded-using-stylemanager-loadstyledeclarations-is-not-applying-in-flex4-11) | [Local Styles](https://stackoverflow.com/questions/36573023/android-apply-a-style-to-a-single-view) can be applied to individual views |
| [Inheritance of styles](https://stackoverflow.com/questions/37527142/flex-stylemanager-getstyledeclaration-returns-null)             | [Parent theme inheritance](https://stackoverflow.com/questions/11779679/setting-android-theme-background-color) enables themes to extend settings |
| [Dynamic style application](https://stackoverflow.com/questions/204924/how-do-you-dynamically-load-a-css-file-into-a-flex-application)   | [Runtime theming](https://stackoverflow.com/questions/70679085/android-compose-modular-app-design-how-to-manage-theming) supports dynamic changes |

### Adobe Flex MXML to Android XML

| **Adobe Flex MXML**                                                                              | **Android XML**                                                                                                   |
|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| [`<s:Group>` / `<s:Panel>`](https://stackoverflow.com/questions/22632984/spark-group-vs-spark-panel)   | [`<LinearLayout>` / `<RelativeLayout>`](https://stackoverflow.com/questions/15216397/why-to-use-relativelayout-over-linearlayout-in-android-which-has-performance) |
| [`<s:Label>`](https://stackoverflow.com/questions/29745654/how-to-center-text-in-spark-label)          | [`<TextView>`](https://stackoverflow.com/questions/10252826/how-to-center-text-within-a-textview)                      |
| [`<s:TextInput>`](https://stackoverflow.com/questions/22885162/restricting-input-in-flex-textinput)       | [`<EditText>`](https://stackoverflow.com/questions/14957212/android-how-to-restrict-edittext-input-type)               |
| [`<s:Button>`](https://stackoverflow.com/questions/26599069/flex-button-click-event-not-firing)           | [`<Button>`](https://stackoverflow.com/questions/24689240/how-to-remove-default-button-background-in-android)             |
| [`<s:Image>`](https://stackoverflow.com/questions/19797282/adobe-flex-spark-image-not-displaying)          | [`<ImageView>`](https://stackoverflow.com/questions/10793235/android-imageview-not-displaying-image)                    |
| [`fx:Script` (event handling)](https://stackoverflow.com/questions/2042645/flex-mxml-click-event)        | [`onClick` attribute](https://stackoverflow.com/questions/4747543/android-onclick-not-being-called)                     |
