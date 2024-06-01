# Softwares

|Software|Archive filename|
|:---|:---|
|[Comment Generator](https://lib.kilinbox.net/comegene/index.cgi)|hcg_0_0_8b.zip|
|[Comment Generator Kai](https://twinstraycat.kagome-kagome.com/commegene/commentgenerator_kai)|CommentGenerator改.zip|
|[Multi Comment Viewer](https://ryu-s.github.io/app/multicommentviewer)|MultiCommentViewer_v0.6.32_stable.zip|

# Install

## Comment Generator
1. Download **"hcg_0_0_8b.zip"** file from "[KILINBOX](https://lib.kilinbox.net/comegene/index.cgi)".
2. Unzip the file to make **"CommentGenerator0.0.8b"** folder.
3. Move the folder to any place on your drive.

## Comment Generator Kai
1. Download **"CommentGenerator改.zip"** file from "[気分は野良猫](https://twinstraycat.kagome-kagome.com/commegene/commentgenerator_kai)".
2. Unzip the file to make **"CommentGenerator改"** folder.
3. Copy all files in **"CommentGenerator改"** folder to **"CommentGenerator0.0.8b"** folder and override.

## Multi Comment Viewer
1. Download **"MultiCommentViewer_v0.6.32_stable.zip"** file from "[コメビュとかツールとか](https://ryu-s.github.io/app/multicommentviewer)".
2. Unzip the file to make **"MultiCommentViewer_v0.6.32_stable"** folder.
3. Move the folder to any place on your drive.

# Settings

## Comment Generator
1. Run Comment Generator. (**"hcg_setting_ex.exe"** in **"CommentGenerator0.0.8b"** folder)
2. Set the **"CommentGenerator0.0.8b"** folder. (push "参照" button of "コメジェネの場所" at "基本設定" tab)
3. Set any font and size. ("フォント" and "フォントサイズ" at "基本設定" tab)
4. Set "余白" is "0" and "改行" is "[4]". ("詳細設定" tab)
5. Set "文字の最大長" is about 90% pixel of cambus width. ("詳細設定" tab)

## Edit "CommentGenerator.html"
1. Open **"CommentGenerator.html"** by text editor. (in **"CommentGenerator0.0.8b"** folder)
2. Set framerate(53 line) is "60" for moving smooth.
3. Set any cambus width and height(670 line).

## Multi Comment Viewer
1. Run Multi Comment Viewer. (**"MultiCommentViewer.exe"** in **"MultiCommentViewer_v0.6.32_stable"** folder)
2. Choose menu "プラグイン">"コメジェネ連携".
3. Confirm "設定ファイルの場所" is **"C:\Users\(username)\AppData\Roaming\hcg\setting.xml"**.
4. Checkbox on "HTML5コメジェネと連携".
5. Close the dialog.
6. Push "追加" button and select stream service (ex."YoutubeLive").
7. Set your channel or streaming URL and checkbox on "保存".

## OBS Studio
1. Add "Browser" to source, and show properties.
2. Checkbox on "Local file".
3. Push "Reference" button and set "CommentGenerator.html" in "CommentGenerator0.0.8b" folder.
4. Set "Width" and "Height" are same value of writen in "CommentGenerator.html".

# Let's stream
1. Run OBS Studio and prepare your streaming.
2. Run Multi Comment Viewer.
3. Push "接続" button of your channel or streaming URL.
4. Start your streaming on OBS Studio. 

# Trouble shooting
1. Delete "C:\Users\(username)\AppData\Roming\hcg\setting.xml" file.
2. Try reset of Comment Generator.
3. Or delete Comment Generator and restart from download.