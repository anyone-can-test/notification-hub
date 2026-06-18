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

A registered flow is required to send flow messages.


1. Select a flow.
2. Set recipients. Recipients can be set by direct input, selection from an address book, or file upload.
    * For direct input or selection from an address book, enter template placeholders together when setting recipients.
    * For file upload, you must enter recipient information and template placeholders in the file.
    * Recipient settings are covered in detail below.
3. Set a statistics key.
4. Set the sending time. For scheduled delivery, set the delivery date and time.
    * The scheduled delivery time can be set up to 30 days from the current time.
5. Click **Send** to send the message.

You can use the **Copy Input Values (JSON)** button to copy the delivery settings in JSON format.


<a id="send-individual-message-channels"></a>

## Send Individual Message Channels

1. Select whether to use a template, and if using a template, choose the template.
    * For Alim Talk, select a sender profile and choose a template registered with that sender profile.
2. Set up recipients. You can set up recipients by entering them directly, selecting from an address book, or uploading a file.
    * For direct input or address book selection, enter the template placeholders along with the recipient information.
    * For file upload, you must enter recipient information and template placeholders in the file.
    * Recipient setup is covered in detail below.
3. If you are not using a template, write the message subject and content.
    * How to write subjects and content for each message channel is covered in detail below.
4. Set the send time. For scheduled sending, set the date and time to send.
    * The scheduled send time can be set up to 30 days from the current time.
5. Click **Send** to send the message.

You can use the **Copy Input Values (JSON)** button to copy the send settings in JSON format.

<a id="how-to-set-up-receivers"></a>

### How to Set Up Recipients

<a id="select-receivers-from-direct-receiver-input-and-address-book"></a>

#### Direct Input and Address Book Selection

* For flow sending, all contact information for the message channels configured in the flow must be filled in before sending.
* For direct input in flow sending, enter all contact information for each recipient for the message channels configured in the flow.
* For address book selection in flow sending, you can only select recipients who have all contact information set up for the message channels configured in the flow.
* For individual message channel sending, enter the contact information that corresponds to the message channel.
* For push tokens, enter the push type and the token generated on the device.

<a id="upload-file"></a>

#### File Upload

* Download the template for the recipient contact list file.
* Each row represents a recipient, and each column represents the recipient's contact information.
* The push token column is a JSON object consisting of the contact type and token. You can enter up to 6 tokens per recipient.

The template structure for the recipient contact list file is as follows:

| contactPhoneNumber | contactEmailAddress | contactTokenJson1..6 |
| - | - | - |
| Recipient's mobile phone number | Recipient's email address | {"contactType": "contact_type", "token": "push_token" } |

<a id="how-to-write-a-message-title-and-content"></a>

### How to Write a Message Subject and Content

<a id="sms"></a>

#### SMS
* Select the sender number and message purpose. If the message purpose is advertising, select the 080 opt-out number.
* Select the sending type. The sending types are SMS (short message), LMS (long message), and MMS (media long message).
* The character set that can be used commonly across SMS, LMS, and MMS is EUC-KR.
    * [Wikipedia EUC-KR link](https://ko.wikipedia.org/wiki/EUC-KR)
* SMS supports up to 90 bytes — up to 45 Korean characters or 90 English characters.
* LMS and MMS support up to 2,000 bytes — up to 1,000 Korean characters or 2,000 English characters.
* MMS supports image attachments.
* If message sending fails due to a blocked sender number, check the phone scam text blocking service.
    * [Phone scam text blocking service guide](../service-policy-and-precondition/sms#about-phone-scam-blocking-services)
* If the sending result shows success but the recipient did not receive the message, check the carrier spam blocking service.
    * [Carrier spam blocking service guide](../service-policy-and-precondition/sms#about-carrier-spam-text-blocking-services)
* For authentication SMS messages, the authentication phrase must be included.
      * Authentication phrases: auth, password, verif, にんしょう, 認証, 비밀번호, 인증

##### Image Specifications for MMS Attachments

* Maximum MMS size: files up to 1000×1000 pixels
* Supported MMS specifications: up to 300 KB per image; if there are 3 images, the combined total must be 800 KB or less. Supported formats: .jpg, .jpeg files


<a id="international-sms"></a>

#### International SMS
International SMS is sent as a Concatenated Message depending on encoding and the number of characters.

* A Concatenated message is a service that makes a message appear as one long text on the device — similar to an LMS domestically — to overcome the character limit of international SMS sending.
  The Concatenated message feature may be available or restricted depending on the number of characters in the body, encoding, and support from international mobile carriers.
* If Concatenated message is not supported, the device may receive multiple short messages.
* The header added during the Concatenated message process takes up space in the message body (approximately 6 bytes) for message linking, which reduces the number of characters you can enter.
* Charges are based on the number of Concatenated messages generated.

| Encoding | 1 message | 2 messages | 3 messages | 4 messages | 5 messages |
| --- | --- | --- | --- | --- | --- |
| UCS-2<br>(Unicode) | 70 characters | 134 characters<br>(=67×2) | 201 characters<br>(=67×3) | 268 characters<br>(=67×4) | 335 characters<br>(=67×5) |
| GSM-7bit | 160 characters | 306 characters<br>(=153×2) | 459 characters<br>(=153×3) | 612 characters<br>(=153×4) | 765 characters<br>(=153×5) |


<a id="rcs"></a>

#### RCS

1. Select the sender brand and chatroom (sender number).
2. Select the message purpose. If it is for advertising, select the 080 opt-out number.
3. Select the sending type. To use an RCS Biz Center template, you must set the template option to **Use**. Otherwise, only SMS, LMS, and MMS can be selected.
    * SMS supports up to 100 Korean or English characters and allows up to 1 button.
    * For authentication SMS messages, the authentication phrase must be included.
      * Authentication phrases: auth, password, verif, にんしょう, 認証, 비밀번호, 인증
    * Buttons cannot be added to authentication SMS messages.
    * LMS Standard type supports up to 30 characters for the body title and up to 1,300 characters for the body content, regardless of language, and allows up to 3 buttons.
    * For LMS Format type — Basic and Title Highlight — the main title supports up to 17 characters, the body title up to 30 characters, the body content up to 1,300 characters, and allows up to 2 buttons.
    * For LMS Format type — Paragraph — the main title supports up to 17 characters, the body title up to 30 characters, the body content up to 1,300 characters, and allows up to 2 inline buttons.
        * Additionally, up to 3 body sections can be added, and the combined total of all body titles and body content must not exceed 1,300 characters.
    * MMS supports up to 30 characters for the title and up to 1,300 characters for the content per card, regardless of language, along with 1 image and up to 2 buttons per card.
        * MMS allows you to choose from horizontal, vertical, and slide layouts in the detailed settings.
        * When the slide layout is selected, you can add between 3 and 6 slides.
    * If a free template is selected from the RCS Biz Center template, you can enter up to 90 characters for the message.
    * RCS Biz Center templates require prior registration in RCS Biz Center.
    * When sending integrated message types for advertising purposes, the message must include the "(Ad)" phrase and the free opt-out phrase.
        * For integrated SMS cards, since there is no subject, the "(Ad)" phrase must be included at the beginning of the body, and the free opt-out phrase and 080 number must be included at the end of the body.
        * For integrated LMS cards and integrated MMS cards, the "(Ad)" phrase must be included at the beginning of the subject, and the free opt-out phrase and 080 number must be included at the end of the body.

!!! danger "Caution"
    * If a copy button is included in an integrated message type (integrated SMS card, integrated LMS card, integrated MMS card), it cannot be received on iOS devices.
    * If a GIF image is attached to an integrated MMS card, it cannot be received on iOS devices.

##### RCS Group ID
* Message statistics can be checked in RCS Biz Center only for messages that include a Group ID.
* We recommend that you set a Group ID for each message that you want to analyze.
* Aggregation is performed for 4 days from the send date of the same Group ID (D+3).
* Aggregation is performed only when the number of successfully sent messages with the same Group ID and the same message format reaches approximately 500 (with at least 100 successfully sent messages per carrier).
* You can search within a maximum of 31 days in the most recent 18 months. When querying, make sure to include the campaign start date.
* Duplicate button clicks by the same customer within 1 day are excluded.

##### RCS Button Types
* Open chatroom
    * Sends the configured message to the configured phone number.
    * Enter the button name, then enter the phone number to send the message to.
    * Enter the content of the message to send.
* Copy
    * Copies the configured value.
    * Enter the button name, then enter the value to be copied when the button is clicked.
* Make a call
    * Makes a call to the configured phone number.
    * Enter the button name, then enter the phone number to call when the button is clicked.
* Show map/Search map
    * Shows the configured location in a map app.
    * Enter the button name, then enter the latitude and longitude of the location.
    * Enter the location name and map URL. (URL including <span>https://</span>)
* Share current location
    * The recipient sends their current location to the sender as a message.
    * Enter the button name.
* URL link
    * Connects to a web link.
    * Enter the button name, then enter the link to connect to when the button is clicked.
    * When entering the link, 'http://' or 'https://' must be included.
* Add to calendar
    * Adds an event to the recipient's calendar app.
    * Enter the button name, then select the event start date and end date.
    * Enter the event title and content.


<a id="alimtalk"></a>

#### Alim Talk

* Select a sender profile and a template registered with that sender profile.
* Alim Talk only supports template sending, so no additional content input is required.
* When sending a shared Alim Talk template, you must also select a sender profile. Since a shared Alim Talk template is not tied to a specific sender profile, it is sent using the selected sender profile.

#### Brand Message

Brand messages can only be sent for advertising purposes.

1. Select a sender profile.
2. Select whether to use a template.
    * If using a template, choose a template registered with the sender profile.
    * If not using a template, select a message type and write the content.
3. Select whether to enable push notifications.
    * If you select **Do not use** for push notifications, the message push notification will not be sent.
4. If not using a template, select a message type.
    * **Text**: Up to 1,300 characters (including spaces, Korean and English) + up to 5 link buttons (vertical layout)
    * **Image**: Up to 1,300 characters (including spaces, Korean and English) + 1 image + up to 5 link buttons (vertical layout)
    * **Wide Image**: Up to 76 characters (including spaces, Korean and English) + 1 image + up to 2 link buttons
    * **Wide Item List**: 1 title + 3–4 list items (image + item) + up to 2 link buttons (horizontal layout). The first item title supports up to 25 characters, and the 2nd through 4th item titles support up to 30 characters.
    * **Carousel Feed**: Up to 6 items, each consisting of a 20-character title text + 180-character body text + image + 2 link buttons (horizontal layout)
    * **Premium Video**: A video uploaded to KakaoTV + 20-character header text + 76-character body text + 1 link button
    * **Commerce**: A type that highlights product prices and discount information. 20-character title text + 34-character supplementary information text + up to 2 link buttons (horizontal layout)
    * **Carousel Commerce**: A type that presents product information in a catalog format. Up to 6 items, each consisting of a 30-character title text + 34-character supplementary information text + up to 2 link buttons (horizontal layout). All images must have the same aspect ratio.
5. If there is an image, select it. You must first register the image before attaching it.
6. You can insert buttons.
7. Select the target audience type.
    * **Send to customers**: Sends to users who have agreed to receive marketing messages from the advertiser. Registering an 080 opt-out number is required.
    * **Send to friends**: Sends to all KakaoTalk channel friends.
8. If sending to customers, select the targeting type.
    * **M**: Sends advertising messages to all users who have agreed to receive marketing messages.
    * **N**: Sends advertising messages to users who have agreed to receive marketing messages, excluding channel friends.
    * **O**: Sends advertising messages to channel friends among users who have agreed to receive marketing messages.
9. If sending to customers, set the 080 opt-out number.
    * You can use the 080 opt-out number configured in the sender profile, or enter one manually.
10. Select whether to configure a fallback message.
    * If the brand message fails to send, it can be sent as a text message instead.
11. Add recipients.
12. Click **Send** to send the message.

##### Brand Message Button Types

| Button Type | Description |
| --- | --- |
| Web link | Opens a mobile or PC web page. |
| App link | Launches an app using a custom scheme. Set the Android and iOS schemes separately. |
| Bot keyword | The button name is delivered to the agent. |
| Message forwarding | The button name and message body are delivered to the agent. |
| Switch to consultation | Connects to a consultation chat. |
| Switch to bot | Invokes the chatbot. |
| Business form | Invokes the configured business form. |
| Add channel | Adds the sending channel. Can only be used at the last button position. |

<a id="email"></a>

#### Email

1. Select the message purpose.
    * If you select advertising as the message purpose, additional input is required.
        * The "(Ad)" phrase must appear at the beginning of the subject line.
        * The body must display the sender's name, email address, phone number, and address.
        * An opt-out link in both Korean and English must be included, along with technical measures to allow recipients to opt out.
        * Users who have registered an opt-out will not receive advertising emails.
        * When you select advertising as the message purpose, a notification pop-up appears and you configure the opt-out guidance text.
2. Enter the sender address. You can enter the sender name and email address in name format.
    * If you send in the format "Sender Name<sender_email>", it will be displayed to the recipient as the sender's name and email address.
3. Attach files by uploading them directly or selecting from registered files.
    * You can upload up to 10 attachments, and each file must be 30 MB or less.
    * The total size of all attachments cannot exceed 30 MB.
    * You can attach up to 30 MB, but depending on the attachment limit policy of the receiving email system (gmail.com, naver.com, etc.), we recommend attachments that are 10 MB or less, as they may be rejected for exceeding the limit or result in a higher spam flagging rate.


##### Notes on Sending Advertising Emails

When sending commercial advertising emails or promotional emails in accordance with the Telecommunications Network Act, you must comply with the following requirements. ([See related information from KISA](https://spam.kisa.or.kr/spam/cm/cntnts/cntntsView.do?mi=1061&cntntsId=1086)) <br>


1. Advertising emails must only be sent to recipients who have explicitly consented to receive them. If a dispute arises due to a violation of this requirement, the responsibility lies with the sender of the advertising email.
2. The "(Ad)" phrase must appear at the beginning of the subject line.
3. The body must include sender information such as the sender's name, email address, phone number, and address.
4. The body must include instructions that make it easy for recipients to express their intent to opt out or withdraw their consent.
5. Technical measures must be implemented so that recipients can easily opt out or withdraw their consent by clicking an [Opt-out] link or similar element in the body. In this case, both the instructions and the technical measures must be provided in Korean and English.

```
메일 수신을 원치 않으시면 [수신 거부]를 클릭하세요.
If you do not want to receive it, please click a [Unsubscription].
```

NHN Cloud provides the following technical measures for advertising emails to help you comply with the Telecommunications Network Act.

- Inserts the "(Ad)" phrase in the subject line.
- Provides an opt-out feature in both Korean and English so that recipients can choose to opt out.
- Does not send advertising emails to email addresses that have registered an opt-out.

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
    * Enter a representative number for the sending contact.
    * In the opt-out guide, enter instructions on how to opt out of push messages in the app.
        * Example: To opt out: Settings > Notification Settings
3. Select the input type. If you select JSON as the input type, you must enter all content in JSON format.
4. Select whether to use HTML styling.
    * Using HTML styling allows HTML to be rendered on Android devices.
    * iPhone (iOS) does not support HTML styling.
    * If you send a message with HTML styling, you must write separate messages for Android and iPhone.
5. You can send push messages in various formats by adding buttons, images, and more.
    * To properly display buttons and images in push messages received on a device, the SDK must be applied to the app.
        * [Android SDK](https://docs.nhncloud.com/ko/nhncloud/ko/nhncloud-sdk/push-android/)
        * [iOS SDK](https://docs.nhncloud.com/ko/nhncloud/ko/nhncloud-sdk/push-ios/)


<a id="button"></a>

#### Button

| Name | Description |
| --- | --- |
| Name | The name of the button |
| Type | The type of button: Reply (REPLY), Open App (OPEN_APP), Open URL (OPEN_URL), Dismiss (DISMISS) |
| Send button name | If the button type is Reply, you can set the send button name on iOS. |
| Link | The link to navigate to or execute when the button is pressed. Applies when the button type is Open URL. |
| Hint | A description of the button. |

<a id="type-of-buttons"></a>

#### Button Types
- Reply
    - Activates the direct reply feature.
    - When the user taps the send button, the user's input text is delivered to the action listener.
- Open App
    - Launches the app.
    - The full message content is delivered through the action listener. You can implement features such as navigating to a specific page by including information in the message.
- Open URL
    - Executes the URL (https://...) or scheme (scheme://...) entered in the link field.
    - If a URL is entered, the web browser launches and loads that URL.
    - If a scheme is entered, it executes the scheme predefined in the app.
- Dismiss
    - Closes the notification.

<a id="media"></a>

#### Media

| Name | Description |
| --- | --- |
| Location | The location of the media: 'REMOTE' or 'LOCAL' |
| Address | The address where the media is located — can be a URL, URI, etc. |
| Type | Choose from image, GIF, video, or sound. (Android supports images only.) |
| Extension | The file extension of the media, such as .png or .avi. |
| Expand | Media expand feature, available on Android only. |

<a id="specify-media-files"></a>

#### Specify Media Files
- External
    - Downloads and uses the media file at the entered URL.
    - Android
        - To use HTTP on Android Pie or later, you must configure <a href="http://docs.toast.com/ko/TOAST/ko/toast-sdk/push-android/#android-p">network-security-config</a>.
    - iOS
        - To use HTTP on iOS 9 or later, you must configure ATS (app transport security) in the Info.plist file.
        - You must enter the actual file extension of the media file in the extension field. (e.g., jpg, png, mp4, wav, ...)
- Internal
    - Uses resources included within the app.
    - Android
        - The file must be added to 'res > drawable' in advance.
        - Since the resource is accessed via a resource identifier, enter the file name without the extension in 'richMessage.media.source' when writing the message.
        - On Android, file names are used as resource identifiers, so you cannot use the same file name even with different extensions.
          Supported image formats are png, jpg, and gif. (Video and audio media formats are not currently supported.)
    - iOS
        - Resources must be added in advance to the <a href="http://docs.toast.com/ko/TOAST/ko/toast-sdk/push-ios/#notification-service-extension">Notification Service Extension</a> project that creates rich messages.
        - Add the file or directory to the 'NotificationServiceExtension' project in Xcode.
        - Verify that the file has been added correctly in 'Build Phases > TARGETS'.
        - Since the resource is accessed via bundle resources, the full file name including the extension is required.
        - Enter the file name that you added in 'richMessage.media.source' when writing the message.

<a id="media-type"></a>

#### Media Types
- Image

| | Android | iOS |
| - | - | - |
| Supported formats | JPEG, PNG, GIF | JPEG, PNG, GIF |
| GIF animation | Not supported | Supported |
| File size | No limit | 10 MB |
| Recommendations | Landscape image with 2:1 ratio recommended<br>Small: 512×256<br>Medium: 1024×512<br>Large: 2048×1024 | Landscape image recommended<br>Maximum size: 1038×1038 |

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
| Location | Location: 'REMOTE' or 'LOCAL' |
| Address | The address where the image is located — can be a URL, URI, etc. |

<a id="groups"></a>

#### Groups
This feature is available on Android only. Sets a group for notifications and groups notifications with the same group key together.

| Name | Description |
| --- | --- |
| Key | The group key |
| Description | A description of the group |

<a id="notification-sound"></a>

#### Notification Sound
| | Android | iOS |
| - | - | - |
| Supported formats | MP3, PCM/WAVE, Vorbis | Linear PCM, MP4(IMA/ADPCM), μ-law, aLaw |
| Extension | .mp3, .wav, .ogg | .aiff, .wav, .caf |
| Play time | No limit | 30 seconds |

- Only resources included within the app can be specified. (External URLs are not supported.)
- Android
    - Resources must be added to the 'res > raw' folder in advance.
    - Since the resource is accessed via a resource identifier, the file extension is ignored.
    - Works only on versions below Android Oreo.
- iOS
    - Resources must be added as bundle resources to the app project in advance.
    - Since the resource is accessed via bundle resources, the full file name including the extension is required.