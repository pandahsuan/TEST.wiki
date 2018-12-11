
# My Phone
使用Photos Framework (iOS8.0以上）, 由PHAsset取得iPhone上相機膠卷的相片/影片/相簿。播放相片，影片LivePhoto。可刪除/上傳照片，影片LivePhoto至NAS/由Share Extension分享。
PHAsset相關資訊儲存於`QBM_PLAssetModel`Class。
ALAsset則處理 <iOS8.0的相機膠卷照片/影片。

## My Phone - Album
  - QNAPBaseClass - [QBU_AlbumPickerViewController](http://192.168.83.239/Product_iOS/QnapBaseClass_iOS/blob/master/BaseClass/ViewController/PhotoLibrary/QBU_AlbumPickerViewController.m)

  - Qphoto inheritance - [QNAlbumPickerViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/PhotoLibraryViewController/more/QNAlbumPickerViewController.m)

    <pre>- (void)refreshAlbums;</pre>
透過`QBM_PhotoLibraryManager.getAllAlbumWithFilter()`取得所有相簿資訊`QBM_PLAlbumModel`。所有相簿列於左側欄選單。

## My Phone - Photo
  - QNAPBaseClass - [QBU_PLPhotoPickerViewController](http://192.168.83.239/Product_iOS/QnapBaseClass_iOS/blob/master/BaseClass/ViewController/PhotoLibrary/QBU_PLPhotoPickerViewController.m)
   - Qphoto inheritance - [PLPhotoPickerViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/PhotoLibraryViewController/QNPhotoLibraryManager.m)

    <pre>- (void)refreshCollectionViewWithCompletion:(void(^)())completion;</pre>   
    經由setModel設定`QBM_PLAlbumModel`後，由`QBM_PhotoLibraryManager.getAssetsFromFetchResult()`取得相簿內所有的Media item(`QBM_PLAssetModel`)。

## [AbstractPSViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/PSCommonViewController/AbstractPSViewController/AbstractPSViewController.m)
`PSPrivatePhotosViewController`, `PSFolderPhotoViewController`, `PSDownloadFolderViewController`, `PSTrashCanViewController`, `SettingsViewController`, `CameraSettingViewController`, `PSAlbumViewController`, `PSAlbumDetailViewController`, `SearchResultsViewController`, `PSBackgroundTaskViewController`皆繼承自AbstractPSViewController。

### Camera
  - <pre>- (UIView *)addCameraButton;</pre>
    增加拍照/錄影button。

  - Server支援即拍即傳 [QFServer activeServer].instantUploadSupport == YES
    - 相機
       <pre>- (void)captureMediaFromCustomCameraVC:(QNCameraType)cameraType;</pre>
       開啟自訂的相機頁面，以分割檔案的方式錄影上傳。
    - 上傳
       <pre>- (void)uploadCapturedPhotoFromPath:(NSString *)imagePath time:(NSNumber*)cameraTime; //照片</pre>
       將照片儲存至暫存資料夾`NSHomeDirectory()/Library/Caches/CameraUploadCacheDir`，依序上傳照片。

       **即拍即傳影片/連拍/縮時攝影上傳由`QNRecordUploadManager`使用`WebSocket`上傳資料。**

  - Server不支援即拍即傳 [QFServer activeServer].instantUploadSupport == NO
    - 相機
      <pre>- (void)captureImageFromImagePicker; // 照片 </pre>
      <pre>- (void)captureMediaFromImagePicker; // 影片 </pre>
      開啟原生相機`UIImagePickerController`, 將錄製好的相片影片存於iPhone相機膠卷後再上傳至NAS。
    - 上傳
      <pre>- (void)uploadCapturedMediaAtPath:(NSURL *)videoPath;</pre>
      以原生相機拍照錄影後由`ALAssetsLibrary`取得NSURL後上傳至NAS。

### Upload path
  <pre> -(void) addCustomPathPicker;</pre>
  由`PSCustomPathPickerViewController`選擇NAS上資料夾，將手機相機膠卷相片影片或Camera拍攝之相片影片上傳至指定的資料夾。

### Quick start
- 第一次安裝Qphoto並登入NAS後，啟用導覧。
   <pre>- (void)addQuickStartView:(NSInteger)step;</pre>
   依步驟顯示Quick start view page.

# Shared Photo/Private Photo/Qsync
[PSPrivatePhotosViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/PSPrivatePhotosViewController/PSPrivatePhotosViewController.m)

- Fetch Data
  <pre>-(void) fetchDataFormPhotoStation;</pre>
  依據相片類別`QTSHTTPPSSystemCollectionType`和顯示模式`PSViewType`，由`PSSystemMediaProxy.getTimeLineDataForCollectionType()`, `PSSystemMediaProxy.getThumbnailDataForCollectionType()`, `PSSystemMediaProxy.getListViewDataForCollectionType()`取得`QNQtsHttpPSMediaEntry` Array。
  
  一次取得數量由`MEDIA_FETCH_LIMIT`定義。
  
- 顯示模式
  - PSViewTypeTimeline, PSViewTypeThumbnail：以`MediaCollectionViewController`顯示 QNQtsHttpPSMediaEntry item。
  - PSViewTypeList：以`MediaTableViewController`顯示 QNQtsHttpPSMediaEntry item。
  
- 即拍即傳 Unfinish task
  - 當有未完成的即拍即傳檔案，顯示狀態在Section 0 。
  - 由AbstractPSViewController.getAllIncompleteUploadTask()從DB中取得未完成的檔案。
  - 經由`NOTIFICATION_UPLOAD_COMPLETED`及`NOTIFICATION_UPLOAD_FAILED` 通知上傳狀態為成功或失敗。

- Multizone
  - 當有NAS有支援Multizone或手機可連接Chromecast或AirPlay時，在右上角顯示Multizone button。
    <pre>[[QNMultizoneManager sharedMultizoneManager] isMultizoneSupport]</pre>
  - 顯示Multizone view
    <pre>- (void)showMultizoneMenu:(id)sender;</pre>
  - 當有Multizone播放時，由`"VideoPlayerClosed"`通知，顯示Mini Player。

    <pre>REFrostedViewController
    -(void) addMiniPlayer:(NSNotification *) notification;</pre>

# Folder

[PSFolderPhotoViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/PSFolderPhotoViewController/PSFolderPhotoViewController.m)

- Fetch Data
  <pre>-(void) fetchDataFormPhotoStation;</pre>
  依據相片類別`QTSHTTPPSSystemCollectionType`和顯示模式`PSViewType`，由`PSSystemMediaProxy.getFolderDataForCollectionType()`取得`QNQtsHttpPSMediaEntry` Array。
  
  一次取得數量由`MEDIA_FETCH_LIMIT`定義。
  
- 顯示模式
  - PSViewTypeFolderThumbnail：以`MediaCollectionViewController`顯示 QNQtsHttpPSMediaEntry item。
  - PSViewTypeFolderList：以`MediaTableViewController`顯示 QNQtsHttpPSMediaEntry item。
  
- 即拍即傳 Unfinish task ： 與Shared Photo/Private Photo/Qsync相同。

- Multizone ： 與Shared Photo/Private Photo/Qsync相同。

# Album
## 相簿列表
[PSAlbumViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/Albums/PSAlbumViewController.m)

- 相簿分類：`QTSHTTPPSListAlbumType`
  - 一般相簿(Album): QTSHTTPPSListAlbumTypeAlbum
  - 智慧相簿(Smart Album): QTSHTTPPSListAlbumTypeSmartAlbum
  - 連拍(Burst):QTSHTTPPSListAlbumTypeBurstAlbum
  - 縮時攝影(Time-lapse): QTSHTTPPSListAlbumTypeTimeLapseAlbum
  - 縮時攝影子相簿：QTSHTTPPSListAlbumTypeTimeLapseSubAlbum
- Fetch Data
  <pre>-(void) fetchDataFormPhotoStation;</pre>
  依據相簿類別`QTSHTTPPSListAlbumType `由`PSSystemMediaProxy.getAlbumListForAlbumType()`取得`QNQtsHttpPSAlbumEntry` Array。

- 顯示模式
  - 一般相簿，智慧相簿以`PSAlbumTableViewController`顯示。
  - 連拍，縮時攝影相簿：以`PSAlbumCollectionViewController`顯示。
- 新增相簿
  <pre>-(void) createNewAlbumWithMedia:(NSArray *)mediaForNewAlbum;</pre>
  - 若由相簿頁面新增，則mediaForNewAlbum = nil，新增沒有media item的相簿。
  - 若由相片頁面`Copy to Album`新增相簿。在<pre>-(instancetype) initWithAlbumType:(QTSHTTPPSListAlbumType)albumType forCopyingMedia:(NSArray *)copyToAlbumArray</pre>時帶入mediaForNewAlbum。
- 分享相簿
  <pre>- (void)shareAlbumsButtonClicked;</pre>
  將多個相簿裡的相片影片做成Sharelink Album並分享。
- 刪除相簿
  <pre>-(void)deleteAlbumsButtonClicked;</pre>
  多選項簿並刪除相簿內的media item。一般與智慧相簿內的實際檔案不會被刪除。連拍與縮時攝影相簿內的實際檔案會一併被刪除。

## 相簿內容

[PSAlbumDetailViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/Albums/PSAlbumDetailViewController.m)

- Fetch Data
  <pre>-(void) fetchDataFormPhotoStation;</pre>
  依相簿ID`QNQtsHttpPSAlbumEntry.photoAlbumId`和顯示模式`PSViewType`，由`PSSystemMediaProxy:getAlbumDetailMediaInTimelineModeForAlbumID()`取得`QNQtsHttpPSMediaEntr` Array。
  
一次取得數量由_MEDIA\_FETCH\_LIMIT_定義。

- 顯示模式
  - PSViewTypeTimeline, PSViewTypeThumbnail：以`MediaCollectionViewController`顯示 QNQtsHttpPSMediaEntry item或子相簿QNQtsHttpPSAlbumEntry。
  - PSViewTypeList：以`MediaTableViewController`顯示 QNQtsHttpPSMediaEntry item或子相簿QNQtsHttpPSAlbumEntry。

- 即拍即傳 Unfinish task ： 與Shared Photo/Private Photo/Qsync相同。

#Download Folder
[PSDownloadFolderViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/PSDownloadFolderViewController/PSDownloadFolderViewController.m)

- Fetch Data
  <pre>-(void)fetchDataFromDb;</pre>
  - 下載檔案儲存於App sandbox的Document/Download路徑下，可由`[CommonUtils getDownloadsFolderPath]`取得路徑。
  - 下載資料儲存於Qphoto.sqlite中，由`DownloadRepository`取得所有已完成的資料`DownloadRepository.getAllCompletedDownloadsForDownloadFolder()`。  

#Help & feedback
  - QNAPBaseClass - [QBU_About](http://192.168.83.239/Product_iOS/QnapBaseClass_iOS/blob/master/BaseClass/ViewController/About/QBU_About.m)

  - Qphoto inheritance - [QNHelpViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/NASLoginMainMenu/About/QNHelpViewController.m)

  <pre>- (void)openFeedback;</pre>
  Feedback : `QBU_FeedbackViewController`。
  
  feedbackType = FEEDBACK\_TYPE\_NORMAL。
  <pre>- (void)openContactSupport;</pre>
  Contact Support : `QBU_FeedbackViewController`。
  
  feedbackType = FEEDBACK\_TYPE\_CONTACT_SUPPORT;
  <pre>- (void)openIntroduction;</pre>
  Introduction : `QNTutorialViewController`。
  <pre>- (void)openRequirements;</pre>
  Requirements : Use UIWebView `QBU_AboutContent`。開啟由`getHtmlFileNameForRequirementsFeatures()`取得的網址。
  <pre>- (void)openDisclaimer;</pre>
  Disclaimer : Use UIWebView `QBU_AboutContent`。開啟由`getHtmlFileNameForDisclaimer()`取得的網址。
  <pre>- (void)openAboutQNAP;</pre>
  About QNAP : openURL開啟由`getAboutPageUrlStrin()`取得的網址。
  
#Contact Support
  Contact Support : `QBU_FeedbackViewController`。
  
  feedbackType = FEEDBACK\_TYPE\_CONTACT_SUPPORT;

#Setting
[SettingsViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/SettingsViewController/SettingsViewController.m)

## Manage QNAP ID
列出已登入之QID list。若尚未登入任何QID，則顯示 **Sign in QNAP ID** Button。

  - QNAPBaseClass - [QBU_AddQIDViewController](http://192.168.83.239/Product_iOS/QnapBaseClass_iOS/blob/master/BaseClass/ViewController/QID/QBU_AddQIDViewController.m)
  - Qphoto inheritance - [QFAddQIDViewController](http://192.168.83.239/Product_iOS/Qphoto/blob/master/Qphoto/Class/View/NASLoginMainMenu/QID/QFAddQIDViewController.m)
    - 透過`QNCloudAPI(QBM_CloudAPI)`取得Qphoto的Client ID，redirectURI, 開啟UIWebView登入QID。

## Download Folder
- 取得Download路徑下的檔案大小 `[CommonUtils getDownloadFolderUsedSize]`。

- 設定下載檔案限制 : NSUserDefaults Key `"Setting_DownloadFolderSize"`
  
## General
### Cache
縮圖會存入Cache資料夾內，由3rd party `AsyncImageLoader.getCacheSize()`取得Cache檔案大小。`AsyncImageLoader.clearCache()`清空Cache檔案。
### Auto Login
當開啟App時是否自動登入NAS list中的第一個NAS。NSUserDefaults Key `"Setting_AutoLogin"`。
### Browsing photo
在`CommonUtils.convertToGalleryMediaFromPSMediaEntry()`將QNQtsHttpPSMediaEntry轉為QMPGalleryItem時會依據瀏覽設定透過`QNQtsHttpPhotoStation.getMediaFileURLWithMediaEntry()`取得相片的URL。

- 瀏覽照片：PSBrowsePhoto
  - 原始圖檔大小(Origianl Size)： PSBrowsePhotoOriginal
  - 縮圖大小(Thunbmail Size)：PSBrowsePhotoThumbnail
- NSUserDefaults Key `"SettingBrowsePhoto"`。

###Reset "Do not notify me again" prompts
重置notify alert。

- NSUserDefaults key `"Warning_HDVideoPlay"`，`"Warning_DownloadFolderHDVideoPlay"`，`"Warning_TUTKInstantUpload"`。

###Always show the 360 button
是否在播放頁面Navigation bar永遠顯示360 button。

- NSUserDefaults Key `"Setting_Show360Button"`。

###Use Native Player
On : 播放影片時，以AVPlayer播放為優先。若檔案格式不支援，則以VLCPlayer播放。
Off : 以VLCPlayer播劾放影片。

- NSUserDefaults Key `"SettingNativePlayer"`。

### Region
設定所在地區。

- QBM_AppRegionGlobal： 
  - Default port : **8080**
  - Default SSL port : **443**
  - myqnapcloud domain : **myqnapcloud.com**。
- QBM_AppRegionChina : 
  - Default port : **5000**
  - Default SSL port : **5001** 
  - myqnapcloud domain : **myqnapcloud.cn**。
- QBM_AppRegionNone : 
  - 尚未設定Region，在App launch時即開啟Region設定頁面。

## Policy For Uploading and Downloading Files

### Wi-Fi Only
若開啟Wi-Fi Only，在3G/4G連線時無法上傳/下載/即拍即傳。

- NSUserDefaults Key `"Setting_WifiOnly"`。

### Background data transfer
若開啟背景傳輸，App縮到背景後，在偵測GPS移動時，會繼續上傳下載檔案。

- NSUserDefaults Key `"Setting_UseBackgroundTask"`。

### Live Photo
上傳iPhone Live Photo時，僅上傳相片或相片影版皆上傳。

- PSLivePhotUpload：
  - PSLivePhotoUploadPhotoOnly：僅上傳相片。
  - PSLivePhotoUploadPhotoVideo：上傳相片和影片。
- NSUserDefaults Key `"SettingLivePhotoUpload"`。


## Slideshow Settings

### Order of photos
播放投影片的順序。

- PSPlayOrder：
  - PSPlayOrderSequence：依序。
  - PSPlayOrderRandom：隨機。
- NSUserDefaults Key `"Setting_SlideshowPlayOrder"`。


### Slideshow Music
設定播放投影片時的音樂。開啟`PSSlideShowMusicViewController`頁面。

- Select Music：Import `MediaPlayer`framework，開啟`MPMediaPickerController`選擇音樂，取得MPMediaItem list，並以**MPMediaItemPropertyPersistentID** 組成字串製作成播放清單存至NSUserDefaults Key `"PSSlideShowMusicPlayList"`。


### Order of music tracks
播放投影片時音樂的順序。

- PSPlayOrder：
  - PSPlayOrderSequence：依序。
  - PSPlayOrderRandom：隨機。
- NSUserDefaults Key `"Setting_SlideshowMusicPlayOrder"`。

### Slidshow Transition Time
播放投影片換片時間`PSPlayTransitionTime`。亦可從Player bottom bar中設定。

- NSUserDefaults Key `"Setting_SlideshowTrasnsitionTime"`。

## Playback Resolution
預設播放畫質`PSPlaybackQuality`。亦可從Player bottom bar中設定。

- NSUserDefaults Key `"Setting_PlaybackQuality"`。

## Download Resolution
下載至下載資料夾或相機膠券的相片畫質。

- PSDownloadSize：
  - PSDownloadSizeAskMe：每次下載詢問
  - PSDownloadSizeOriginal：原始檔案
  - PSDownloadSizeLarge：大縮圖
  - PSDownloadSizeMedium：中縮圖
  - PSDownloadSizeSmall：小縮圖
- NSUserDefaults Key `"SettingDownloadSize"`。


## Auto Upload Photos Form Your Device Using Qfile

## Shared From Other App



#Background Task
