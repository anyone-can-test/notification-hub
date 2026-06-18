<!-- pre-align:aligned sig=49c2107da561 -->

<style>
.page__rnb .lst_rnb_item .rnb_item:first-of-type a {
    display: inline !important;
}
</style>
<h1>Send</h1>

**Notification > Notification Hub > Console User Guide > Send **

<span id="message"></span>

!!! danger "Precaution"
The sender information for the message channel must be registered before sending. For more information about sender information, see **Notification** > **Notification Hub** > ** Console User Guide** > **Start** > **Managing sender information**.


<span id="send-flow-message"></span>

## Flow Message Sending

To send a flow message, you must have a registered flow.


1. Select a flow.
2. Set up recipients. You can set up recipients by direct input, selecting from an address book, or uploading a file.
    * For direct input or selecting from an address book, enter the template placeholders together when setting up recipients.
    * For file upload, you must enter the recipient information and template placeholders in the file.
    * Recipient setup is covered in detail below.
3. Set a statistics key.
4. Set the sending time. For scheduled sending, set the date and time of delivery.
    * The scheduled sending time can be set up to 30 days from the time of sending.
5. Click **Send** to send the message.

You can use the **Copy Input Values (JSON)** button to copy the sending settings in JSON format.


<a id="send-individual-message-channels"></a>

## Send to Individual Message Channels

1. Choose whether to use a template. If you use a template, select one.
    * For Alim Talk, select a sender profile and then select a template registered to that sender profile.
2. Set up recipients. You can set up recipients by entering them directly, selecting them from an address book, or uploading a file.
    * For direct input or selecting from an address book, enter the template placeholders along with the recipient information.
    * For file upload, you must enter recipient information and template placeholders in the file.
    * Recipient setup is covered in detail below.
3. If you are not using a template, write the message subject and body.
    * How to write the subject and body for each message channel is covered in detail below.
4. Set the sending time. For scheduled sending, set the date and time.
    * The scheduled sending time can be set up to a maximum of 30 days from the time of sending.
5. Choose **Send** to send the message.

You can use the **Copy Input Values (JSON)** button to copy the sending settings in JSON format.

<a id="how-to-set-up-receivers"></a>

### How to Set Up Recipients

<a id="select-receivers-from-direct-receiver-input-and-address-book"></a>

#### Direct Input and Selecting Recipients from an Address Book

* For flow sending, all contact information for the message channels configured in the flow must be filled in before sending.
* For direct input in flow sending, enter all contact information for each recipient for the message channels configured in the flow.
* For selecting recipients from an address book in flow sending, you can only select recipients who have all required contact information set for the message channels configured in the flow.
* For sending to an individual message channel, enter the contact information corresponding to that message channel.
* For push tokens, enter the push type and the token generated on the device.

<a id="upload-file"></a>

#### File Upload

* Download the template for the recipient contact list file.
* Each row represents a recipient, and each column represents the recipient's contact information.
* The push token column is a JSON object consisting of a contact type and a token. You can enter up to 6 entries per recipient.

The template structure for the recipient contact list file is as follows:

| contactPhoneNumber | contactEmailAddress | contactTokenJson1..6 |
| - | - | - |
| Recipient's mobile phone number | Recipient's email address | {"contactType": "contact_type", "token": "push_token" } |

<a id="how-to-write-a-message-title-and-content"></a>

### How to Write a Message Subject and Body

<a id="sms"></a>

#### SMS
* Select the sender number and message purpose. If the message purpose is advertising, select the 080 opt-out number.
* Select the sending type. The available sending types are SMS (short), LMS (long), and MMS (multimedia long).
* The character set supported for SMS, LMS, and MMS is EUC-KR.
    * [Go to EUC-KR on Wikipedia](https://ko.wikipedia.org/wiki/EUC-KR)
* SMS supports up to 90 bytes — up to 45 Korean characters or 90 English characters.
* LMS and MMS support up to 2,000 bytes — up to 1,000 Korean characters or 2,000 English characters.
* MMS supports image attachments.
* If sending fails due to a blocked sender number, check the phone scam text blocking service.
    * [Go to the Phone Scam Text Blocking Service guide](../service-policy-and-precondition/sms#about-phone-scam-blocking-services)
* If the sending result shows success but the recipient did not receive the message, check the carrier spam blocking service.
    * [Go to the Carrier Spam Text Blocking Service guide](../service-policy-and-precondition/sms#about-carrier-spam-text-blocking-services)
* For authentication SMS messages, an authentication phrase must be included.
      * Authentication phrases: auth, password, verif, にんしょう, 認証, 비밀번호, 인증

##### Image Specifications for MMS Attachments

* Maximum MMS size: files up to 1000×1000 or less
* Supported MMS specifications: up to 300 KB per image; if there are 3 images, the combined size must be 800 KB or less. Supported file types: .jpg, .jpeg


<a id="international-sms"></a>

#### International SMS
International SMS is sent as a Concatenated Message depending on encoding and character count.

* A Concatenated Message is a service that makes a message appear as one long text on the device — similar to domestic LMS — to overcome the character limit in international SMS sending.
  The Concatenated Message feature is available or restricted depending on the number of characters in the body, the encoding, and support from international mobile carriers.
* If Concatenated Message is not supported, the device may receive multiple short messages.
* The header added during the process of creating a Concatenated Message occupies space in the message body (approximately 6 bytes) for message linking, which reduces the number of characters you can enter.
* Charges are based on the number of Concatenated Message segments.

| Encoding | 1 segment | 2 segments | 3 segments | 4 segments | 5 segments |
| --- | --- | --- | --- | --- | --- |
| UCS-2<br>(Unicode) | 70 characters | 134 characters<br>(=67×2) | 201 characters<br>(=67×3) | 268 characters<br>(=67×4) | 335 characters<br>(=67×5) |
| GSM-7bit | 160 characters | 306 characters<br>(=153×2) | 459 characters<br>(=153×3) | 612 characters<br>(=153×4) | 765 characters<br>(=153×5) |


<a id="rcs"></a>

#### RCS

1. Select a sender brand and chat room (sender number).
2. Select the message purpose. If the purpose is advertising, select the 080 opt-out number.
3. Select the sending type. To use an RCS Biz Center template, set the template option to **Use**. Otherwise, only SMS, LMS, and MMS are available.
    * SMS supports up to 100 characters in Korean or English, and up to 1 button.
    * For authentication SMS messages, an authentication phrase must be included.
      * Authentication phrases: auth, password, verif, にんしょう, 認証, 비밀번호, 인증
    * Buttons cannot be added to authentication SMS messages.
    * LMS Standard type supports up to 30 characters for the body title and up to 1,300 characters for the body content, regardless of Korean or English, with up to 3 buttons.
    * For LMS Format type — Basic and Title Emphasis subtypes — the main title supports up to 17 characters, the body title supports up to 30 characters, the body content supports up to 1,300 characters, and up to 2 buttons can be set.
    * For LMS Format type — Paragraph subtype — the main title supports up to 17 characters, the body title supports up to 30 characters, the body content supports up to 1,300 characters, and up to 2 buttons can be set within the body.
        * In addition, up to 3 body sections can be added, and the combined total of all body titles and body content must be within 1,300 characters.
    * MMS supports up to 30 characters for the title and up to 1,300 characters for the content per card, regardless of Korean or English, along with 1 image and up to 2 buttons per card.
        * MMS provides detailed settings to choose between horizontal, vertical, and slide layouts.
        * When selecting the slide layout, you can add between 3 and 6 slides.
    * If you select a free template from the RCS Biz Center template, you can enter up to 90 characters.
    * RCS Biz Center templates require prior registration in RCS Biz Center.
    * When sending a unified message type for advertising purposes, you must include the "(Ad)" phrase and a free opt-out phrase.
        * For unified SMS cards, since there is no title, the "(Ad)" phrase must be included at the beginning of the body, and the free opt-out phrase along with the 080 number must be included at the end of the body.
        * For unified LMS cards and unified MMS cards, the "(Ad)" phrase must be included at the beginning of the title, and the free opt-out phrase along with the 080 number must be included at the end of the body.

!!! danger "Caution"
    * If a Copy button is included in a unified message type (unified SMS card, unified LMS card, unified MMS card), the message cannot be received on iOS devices.
    * If a GIF image is attached to a unified MMS card, the message cannot be received on iOS devices.

##### RCS Group ID
* Message statistics in RCS Biz Center are available only for messages that include a group ID.
* We recommend setting the group ID for each message that you want to analyze.
* Statistics are aggregated for 4 days (D+3) from the sending date of the same group ID.
* Statistics are aggregated only when the number of successfully sent messages with the same group ID and the same message format reaches approximately 500 (with at least 100 successful sends per mobile carrier).
* You can search within a period of up to 31 days within the most recent 18 months. When searching, make sure to include the campaign sending start date in your query.
* Duplicate button clicks from the same recipient within one day are excluded.

##### RCS Button Types
* Open Chat Room
    * Sends a set message to the configured phone number.
    * Enter the button name and then enter the phone number to send the message to.
    * Enter the content of the message to send.
* Copy
    * Copies the configured value.
    * Enter the button name and then enter the value to be copied when the button is clicked.
* Make a Call
    * Makes a call to the configured phone number.
    * Enter the button name and then enter the phone number to call when the button is clicked.
* Show Map / Search Map
    * Shows the configured location in a map app.
    * Enter the button name and then enter the latitude and longitude of the location.
    * Enter the location name and the map URL (URL including <span>https://</span>).
* Share Current Location
    * The recipient sends their current location to the sender as a message.
    * Enter the button name.
* Open URL
    * Opens a web link.
    * Enter the button name and then enter the link to open when the button is clicked.
    * When entering the link, 'http://' or 'https://' must be included.
* Add to Calendar
    * Adds a schedule to the recipient's calendar app.
    * Enter the button name and then select the schedule start and end dates.
    * Enter the schedule title and content.


<a id="alimtalk"></a>

#### Alim Talk

* Select a sender profile and a template registered to that sender profile.
* Alim Talk supports template sending only, so no body input is required.
* When sending a public Alim Talk template, you must also select a sender profile. Since a public Alim Talk template is not tied to a specific sender profile, it is sent using the selected sender profile.

#### Brand Message

Brand Messages can only be sent for advertising purposes.

1. Select a sender profile.
2. Choose whether to use a template.
    * If you use a template, select a template registered to the sender profile.
    * If you do not use a template, select a message type and write the content.
3. Choose whether to use push notifications.
    * If you select **Do Not Use** for push notifications, no push notification will be sent for the message.
4. If you are not using a template, select a message type.
    * **Text**: Up to 1,300 characters (including spaces, Korean/English) + up to 5 link buttons (vertical layout)
    * **Image**: Up to 1,300 characters (including spaces, Korean/English) + 1 image + up to 5 link buttons (vertical layout)
    * **Wide Image**: Up to 76 characters (including spaces, Korean/English) + 1 image + up to 2 link buttons
    * **Wide Item List**: 1 title with 3–4 list items (image + item) + up to 2 link buttons (horizontal layout). First item title: 25 characters; 2nd–4th item titles: 30 characters.
    * **Carousel Feed**: Up to 6 items, each consisting of a 20-character title + 180-character text + image + 2 link buttons (horizontal layout)
    * **Premium Video**: A video uploaded to KakaoTV + 20-character header text + 76-character text + 1 link button
    * **Commerce**: A type that emphasizes product price and discount information. 20-character title text + 34-character additional info text + up to 2 link buttons (horizontal layout)
    * **Carousel Commerce**: A type that organizes product information in catalog form. Up to 6 items, each consisting of a 30-character title text + 34-character additional info text + up to 2 link buttons (horizontal layout). All images must have the same aspect ratio.
5. If images are included, select the images. You must first register images before attaching them.
6. You can insert buttons.
7. Select the target recipient type.
    * **Send to Customers**: Sends to users who have consented to receive marketing messages from the advertiser. Registration of an 080 opt-out number is required.
    * **Send to Friends**: Sends to all KakaoTalk channel friends.
8. For sending to customers, select the targeting type.
    * **M**: Sends advertising messages to all users who have consented to receive marketing messages.
    * **N**: Sends advertising messages to users who have consented to receive marketing messages, excluding channel friends.
    * **O**: Sends advertising messages to channel friends among users who have consented to receive marketing messages.
9. For sending to customers, configure the 080 opt-out number.
    * You can use the 080 opt-out number configured in the sender profile, or enter one directly.
10. Choose whether to configure an alternative sending message.
    * If a Brand Message fails to send, it can be sent as an alternative SMS message.
11. Add recipients.
12. Choose **Send** to send the message.

##### Brand Message Button Types

| Button Type | Description |
| --- | --- |
| Web Link | Navigates to a mobile or PC webpage. |
| App Link | Launches an app using a custom scheme. Set Android and iOS schemes separately. |
| Bot Keyword | The button name is delivered to the agent. |
| Message Delivery | The button name and message body are delivered to the agent. |
| Switch to Consultation | Connects to the consultation chat. |
| Switch to Bot | Invokes the chatbot. |
| Business Form | Invokes the configured business form. |
| Add Channel | Adds the sending channel. Can only be used in the last button position. |

<a id="email"></a>

#### Email

1. Select the message purpose.
    * If you select advertising as the message purpose, additional input is required.
        * The "(Ad)" phrase must be included at the beginning of the subject line.
        * The sender's name, email address, phone number, and address must be displayed in the body.
        * An opt-out link in both Korean and English must be included, and a technical measure to allow recipients to unsubscribe must be in place.
        * Users who have registered for opt-out will not receive advertising emails.
        * When you select advertising as the message purpose, a notification popup is displayed, and you can configure the opt-out guidance text.
2. Enter the sender address. If you enter it in name format, you can provide both the sender's name and email address.
    * If you send in the format "Sender Name<sender email>", the recipient will see the sender's name and email address.
3. Attach files by uploading them directly or selecting from registered files.
    * You can upload up to 10 attachments, and each file must be 30 MB or less.
    * The total size of all attachments cannot exceed 30 MB.
    * You can attach up to 30 MB, but depending on the attachment limit policy of the receiving email system (gmail.com, naver.com, etc.), we recommend attachments that are 10 MB or less, as they may be rejected for `exceeding the limit` or result in a higher spam flagging rate.


##### Notes on Sending Advertising Emails

When sending commercial advertising emails or promotional emails in accordance with the Telecommunications Network Act, you must comply with the following requirements. ([View related content from the Korea Internet & Security Agency](https://spam.kisa.or.kr/spam/cm/cntnts/cntntsView.do?mi=1061&cntntsId=1086)) <br>


1. Advertising emails must be sent only to recipients who have explicitly consented to receive them. If a dispute arises from a violation of this, the responsibility lies with the sender of the advertising email.
2. The "(Ad)" phrase must be included at the beginning of the subject line.
3. The sender's name, email address, phone number, and address must be displayed in the body.
4. The body must include instructions that allow recipients to easily indicate their opt-out or consent withdrawal.
5. A technical measure must be in place so that recipients can easily choose to opt out or withdraw consent by clicking [Opt-out] or similar within the body. In this case, the instructions and technical measures must be written in both Korean and English.

```
메일 수신을 원치 않으시면 [수신 거부]를 클릭하세요.
If you do not want to receive it, please click a [Unsubscription].
```

NHN Cloud provides the following technical measures for advertising emails to help you comply with the Telecommunications Network Act:

- Inserts the (Ad) phrase in the subject line.
- Provides an opt-out feature in both Korean and English so that recipients can choose to opt out.
- Does not send advertising emails to email addresses registered for opt-out.

##### Keys Provided as Opt-Out Links

| Key | Phrase | Usage Example |
|-------------------------| - |-------------------------------------------------------------------------------------------------------------------------------|
| BLOCK_RECEIVER_LINK | [수신 거부](#) | 메일 수신을 원치 않으시면 ##BLOCK_RECEIVER_LINK##를 클릭하세요. |
| EN_BLOCK_RECEIVER_LINK | [Unsubscription](#) | If you no longer wish to receive these emails, please click the ##EN_BLOCK_RECEIVER_LINK##. |
| JA_BLOCK_RECEIVER_LINK | [受信拒否](#) | メールの受信を希望しない場合、##JA_BLOCK_RECEIVER_LINK##をクリックしてください。 |
| BLOCK_RECEIVER_LINK_URL | - | If you no longer wish to receive these emails, please `<a href='##BLOCK_RECEIVER_LINK_URL##' target='_blank'>click here</a>`. |


<a id="push"></a>

### Push

1. Select the message purpose.
2. If you select advertising as the message purpose, additional input is required.
    * Enter the representative number in the sending contact field.
    * In the consent withdrawal guide, enter the method for opting out of push messages in the app.
        * Example: Opt-out: Settings > Notification Settings
3. Select the input type. If you select JSON as the input type, you must enter all content in JSON format.
4. Choose whether to use HTML styling.
    * Using HTML styling allows HTML to be rendered on Android devices.
    * iPhone (iOS) does not support HTML styling.
    * If you send a message using HTML styling, you must write the Android and iPhone messages separately.
5. You can send push messages in various formats by adding buttons, images, and more.
    * To properly display buttons and images in push messages received on a device, SDK integration is required in the app.
        * [Go to Android SDK](https://docs.nhncloud.com/ko/nhncloud/ko/nhncloud-sdk/push-android/)
        * [Go to iOS SDK](https://docs.nhncloud.com/ko/nhncloud/ko/nhncloud-sdk/push-ios/)


<a id="button"></a>

#### Button

| Name | Description |
| --- | --- |
| Name | The name of the button |
| Type | The type of button: Reply (REPLY), Open App (OPEN_APP), Open URL (OPEN_URL), Dismiss (DISMISS) |
| Send Button Name | If the button type is Reply, you can set the send button name on iOS. |
| Link | The link to navigate to or execute when the button is pressed. Applies when the button type is Open URL. |
| Hint | A description of the button. |

<a id="type-of-buttons"></a>

#### Button Types
- Reply
    - Executes the direct reply feature.
    - When the user touches the send button, the user's input text is delivered to the action listener.
- Open App
    - Launches the app.
    - The full message content is delivered through the action listener. You can implement features such as navigating to a specific page by including information in the message.
- Open URL
    - Executes the URL (https://...) or scheme (scheme://...) entered in the link field.
    - If a URL is entered, a web browser launches and loads the URL.
    - If a scheme is entered, it executes a scheme predefined in the app.
- Dismiss
    - Closes the notification.

<a id="media"></a>

#### Media

| Name | Description |
| --- | --- |
| Location | Where the media is located: 'REMOTE' or 'LOCAL' |
| Address | The address where the media is located; can be a URL, URI, etc. |
| Type | You can select image, GIF, video, or sound. (Android supports images only.) |
| Extension | The file extension of the media, such as .png or .avi. |
| Expand | The media expand feature; available on Android only. |

<a id="specify-media-files"></a>

#### Specify Media Files
- External
    - Downloads and uses the media file at the entered URL.
    - Android
        - To use HTTP on Android Pie (API 28) or higher, you must configure <a href="http://docs.toast.com/ko/TOAST/ko/toast-sdk/push-android/#android-p">network-security-config</a>.
    - iOS
        - To use HTTP on iOS 9 or later, you must configure ATS (App Transport Security) in the Info.plist file.
        - You must enter the actual file extension of the media file in the extension field. (Example: jpg, png, mp4, wav, ...)
- Internal
    - Uses resources included within the app.
    - Android
        - Files must be added to 'res > drawable' in advance.
        - Because access is through a resource identifier, enter the file name without the extension in 'richMessage.media.source' when composing the message.
        - On Android, file names are used as resource identifiers, so you cannot use the same file name even if the extensions differ.
          Supported image formats are png, jpg, and gif. (Video and audio formats are currently not supported.)
    - iOS
        - Resources must be added in advance to the <a href="http://docs.toast.com/ko/TOAST/ko/toast-sdk/push-ios/#notification-service-extension">Notification Service Extension</a> project that generates rich messages.
        - Add the file or directory to the 'NotificationServiceExtension' project in Xcode.
        - Verify that the file has been added correctly in 'Build Phases > TARGETS'.
        - Because access is through bundle resources, the full file name including the extension is required.
        - Enter the added file name in 'richMessage.media.source' when composing the message.

<a id="media-type"></a>

#### Media Types
- Image

| | Android | iOS |
| - | - | - |
| Supported formats | JPEG, PNG, GIF | JPEG, PNG, GIF |
| GIF animation | Not supported | Supported |
| File size | No limit | 10 MB |
| Recommendations | Horizontal image with a 2:1 ratio is recommended<br>Small: 512×256<br>Medium: 1024×512<br>Large: 2048×1024 | Horizontal image recommended<br>Maximum size: 1038×1038 |

- Video

| | Android | iOS |
| - | - | - |
| Supported formats | Not supported | MPEG, MPEG3Video, MPEG4, AVIMovie |
| File size | Not supported | 50 MB |

- Sound

| | Android | iOS |
| - | - | - |
| Supported formats | Not supported | WaveAudio, MP3, MPEG4Audio |
| File size | Not supported | 5 MB |

<a id="big-icon"></a>

#### Large Icon
This feature is available on Android only. Specifies a large icon for the notification. The method for specifying the file is the same as for media files.

| Name | Description |
| --- | --- |
| Location | Where it is located: 'REMOTE' or 'LOCAL' |
| Address | The address where the image is located; can be a URL, URI, etc. |

<a id="groups"></a>

#### Groups
This feature is available on Android only. Sets a group for notifications, and notifications with the same group key are displayed together.

| Name | Description |
| --- | --- |
| Key | The group key |
| Description | A description of the group |

<a id="notification-sound"></a>

#### Notification Sound
| | Android | iOS |
| - | - | - |
| Supported formats | MP3, PCM/WAVE, Vorbis | Linear PCM, MP4 (IMA/ADPCM), μ-law, aLaw |
| Extensions | .mp3, .wav, .ogg | .aiff, .wav, .caf |
| Play duration | No limit | 30 seconds |

- Only resources included within the app can be specified. (External URLs are not supported.)
- Android
    - Resources must be added to the 'res > raw' folder in advance.
    - Because access is through a resource identifier, file extensions are ignored.
    - Works only on versions below Android Oreo.
- iOS
    - Resources must be added as bundle resources to the app project in advance.
    - Because access is through bundle resources, the full file name including the extension is required.