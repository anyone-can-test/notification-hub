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
2. Set the recipients. You can set recipients by entering them directly, selecting from the address book, or uploading a file.
    * If you enter recipients directly or select from the address book, enter the template placeholders along with the recipient information.
    * If you upload a file, you must enter the recipient information and template placeholders in the file.
    * Recipient settings are covered in detail below.
3. Set the statistics key.
4. Set the sending time. For scheduled sending, set the delivery date and time.
    * The scheduled sending time can be set up to 30 days from the current time.
5. Click **Send** to send the message.

You can use the **Copy Input Values (JSON)** button to copy the sending settings in JSON format.


<a id="send-individual-message-channels"></a>

## Send to Individual Message Channels

1. Select whether to use a template. If you are using a template, select the template.
    * For Alim Talk, select a sender profile and then select a template registered to that sender profile.
2. Set up recipients. You can set up recipients by entering them directly, selecting them from an address book, or uploading a file.
    * When entering directly or selecting from an address book, enter the template placeholders at the same time as setting up the recipients.
    * When uploading a file, you must enter recipient information and template placeholders in the file.
    * Recipient setup is covered in detail below.
3. If you are not using a template, write the message subject and body.
    * How to write the subject and body for each message channel is covered in detail below.
4. Set the send time. For scheduled sending, set the date and time.
    * The scheduled send time can be set up to 30 days from the current time.
5. Click **Send** to send the message.

You can use the **Copy Input Values (JSON)** button to copy the send settings in JSON format.

<a id="how-to-set-up-receivers"></a>

### How to Set Up Recipients

<a id="select-receivers-from-direct-receiver-input-and-address-book"></a>

#### Enter Recipients Directly or Select from Address Book

* For flow sending, all contact information for the message channels configured in the flow must be filled in before sending is possible.
* For flow sending with direct input, enter all contact information for the recipients for the message channels configured in the flow.
* For flow sending with recipients selected from an address book, you can only select recipients whose contact information is fully configured for all message channels set in the flow.
* For individual message channel sending, enter the contact information that corresponds to the message channel.
* For push tokens, enter the push type and the token generated on the device.

<a id="upload-file"></a>

#### File Upload

* Download the template for the recipient contact list file.
* Each row represents a recipient, and each column represents the recipient's contact information.
* The push token column is a JSON object consisting of a contact type and a token. You can enter up to 6 tokens per recipient.

The template structure of the recipient contact list file is as follows:

| contactPhoneNumber | contactEmailAddress | contactTokenJson1..6 |
| - | - | - |
| Recipient's mobile phone number | Recipient's email address | {"contactType": "contact_type", "token": "push_token" } |

<a id="how-to-write-a-message-title-and-content"></a>

### How to Write Message Subject and Body

<a id="sms"></a>

#### SMS
* Select a sender number and message purpose. If the message purpose is advertising, select an 080 opt-out number.
* Select the send type. The available send types are SMS (short message), LMS (long message), and MMS (multimedia long message).
* The character set that can be entered for SMS, LMS, and MMS is EUC-KR.
    * [Go to EUC-KR on Wikipedia](https://ko.wikipedia.org/wiki/EUC-KR)
* SMS supports up to 90 bytes, which is up to 45 Korean characters or 90 English characters.
* LMS and MMS support up to 2,000 bytes, which is up to 1,000 Korean characters or 2,000 English characters.
* MMS supports image attachments.
* If a message fails to send due to a blocked sender number, check the phone scam text blocking service.
    * [Go to Phone Scam Text Blocking Service guide](../service-policy-and-precondition/sms#about-phone-scam-blocking-services)
* If the send result shows success but the message is not received, check the carrier spam blocking service.
    * [Go to Carrier Spam Blocking Service guide](../service-policy-and-precondition/sms#about-carrier-spam-text-blocking-services)
* For SMS messages used for authentication, an authentication phrase must be included.
      * Authentication phrases: auth, password, verif, にんしょう, 認証, 비밀번호, 인증

##### Image Specifications for MMS Attachments

* Maximum MMS size: Files up to 1000×1000 pixels
* Supported MMS specifications: Up to 300 KB per image; if there are 3 images, the combined size must be 800 KB or less. Supported formats: .jpg, .jpeg


<a id="international-sms"></a>

#### International SMS
International SMS is sent as a Concatenated Message depending on the encoding and character count.

* A Concatenated Message is a service that makes a message appear to be connected as one long text on the device, like an LMS in Korea, to overcome the limitation of the number of characters that can be sent in international SMS sending.
  The Concatenated Message feature is available or restricted depending on the number of characters in the body, encoding, and support from international mobile carriers.
* If Concatenated Message is not supported, the device may receive multiple short messages.
* A header added during the creation of a Concatenated Message occupies space in the message body (approximately 6 bytes) for message linking, which reduces the number of characters that can be entered.
* Charges are applied based on the number of Concatenated Messages.

| Encoding | 1 message charged | 2 messages charged | 3 messages charged | 4 messages charged | 5 messages charged |
| --- | --- | --- | --- | --- | --- |
| UCS-2<br>(Unicode) | 70 characters | 134 characters<br>(=67×2) | 201 characters<br>(=67×3) | 268 characters<br>(=67×4) | 335 characters<br>(=67×5) |
| GSM-7bit | 160 characters | 306 characters<br>(=153×2) | 459 characters<br>(=153×3) | 612 characters<br>(=153×4) | 765 characters<br>(=153×5) |


<a id="rcs"></a>

#### RCS

1. Select the sender brand and chatroom (sender number).
2. Select the message purpose. If it is advertising, select an 080 opt-out number.
3. Select the send type. To use an RCS Biz Center template, you must set the template option to **Use**. Otherwise, only SMS, LMS, and MMS are available.
    * SMS supports up to 100 Korean or English characters, and you can set 1 button.
    * For SMS messages used for authentication, an authentication phrase must be included.
      * Authentication phrases: auth, password, verif, にんしょう, 認証, 비밀번호, 인증
    * Buttons cannot be added to SMS messages used for authentication.
    * LMS Standard type supports up to 30 characters for the body subject and up to 1,300 characters for the body content, regardless of Korean or English, and you can set up to 3 buttons.
    * For LMS Formatted type — Basic and Title Emphasis subtypes — the main title supports up to 17 characters, the body subject supports up to 30 characters, and the body content supports up to 1,300 characters. You can set up to 2 buttons.
    * For LMS Formatted type — Paragraph subtype — the main title supports up to 17 characters, the body subject supports up to 30 characters, and the body content supports up to 1,300 characters. You can set up to 2 buttons within the body.
        * Additionally, up to 3 body sections can be added, and the combined total of all body subjects and body content must not exceed 1,300 characters.
    * MMS supports up to 30 characters for the subject and up to 1,300 characters for the content per card, regardless of Korean or English, along with 1 image and up to 2 buttons per card.
        * For MMS, you can select horizontal, vertical, or slide layout in the detailed settings.
        * When slide layout is selected, you can add from 3 to 6 slides.
    * If you select a free template from the RCS Biz Center templates, up to 90 characters can be entered.
    * RCS Biz Center templates require pre-registration in the RCS Biz Center.
    * When sending a unified message type for advertising purposes, the message must include the "(Ad)" phrase and a free opt-out phrase.
        * For unified SMS cards, since there is no subject, the "(Ad)" phrase must be included at the beginning of the body, and the free opt-out phrase along with the 080 number must be included at the end of the body.
        * For unified LMS cards and unified MMS cards, the "(Ad)" phrase must be included at the beginning of the subject, and the free opt-out phrase along with the 080 number must be included at the end of the body.

!!! danger "Caution"
    * If a Copy button is included in a unified message type (unified SMS card, unified LMS card, unified MMS card), it cannot be received on iOS devices.
    * If a GIF image is attached to a unified MMS card, it cannot be received on iOS devices.

##### RCS Group ID
* Message statistics can be viewed in the RCS Biz Center only for messages that have a group ID added.
* We recommend that you set the group ID for each message that you want to analyze.
* Statistics are aggregated for 4 days (D+3) from the send date of the same group ID.
* Aggregation occurs only when the number of successfully sent messages with the same group ID and the same message format is approximately 500 (with at least 100 successful sends per mobile carrier).
* You can search within a period of up to 31 days within the last 18 months. When querying, make sure to include the campaign send start date.
* Button clicks from the same customer within a single day are excluded.

##### RCS Button Types
* Open chatroom
    * Sends the configured message to the configured phone number.
    * Enter the button name, then enter the phone number to which the message will be sent.
    * Enter the content of the message to be sent.
* Copy
    * Copies the configured value.
    * Enter the button name, then enter the value to be copied when the button is clicked.
* Make a call
    * Makes a call to the configured phone number.
    * Enter the button name, then enter the phone number to call when the button is clicked.
* Show map/Search map
    * Displays the configured location in a map app.
    * Enter the button name, then enter the latitude and longitude of the location.
    * Enter the location name and map URL (a URL including <span>https://</span>).
* Share current location
    * The recipient sends their current location to the sender as a message.
    * Enter the button name.
* Open URL
    * Opens a web link.
    * Enter the button name, then enter the link to open when the button is clicked.
    * When entering the link, `http://` or `https://` must be included.
* Add to calendar
    * Adds an event to the recipient's calendar app.
    * Enter the button name, then select the event start and end dates.
    * Enter the event title and event content.


<a id="alimtalk"></a>

#### Alim Talk

* Select a sender profile and the template registered to that sender profile.
* Alim Talk only supports template sending, so no body content needs to be entered manually.
* When sending a shared Alim Talk template, you must also select a sender profile. Since shared Alim Talk templates are not tied to a specific sender profile, the message is sent using the selected sender profile.

#### Brand Message

Brand Messages can only be sent for advertising purposes.

1. Select a sender profile.
2. Select whether to use a template.
    * If you are using a template, select the template registered to the sender profile.
    * If you are not using a template, select a message type and write the content.
3. Select whether to use push notifications.
    * If you select **Do not use** for push notifications, message push notifications will not be sent.
4. If you are not using a template, select a message type.
    * **Text**: Up to 1,300 characters of text (Korean or English, including spaces) + up to 5 link buttons (vertical layout)
    * **Image**: Up to 1,300 characters of text (Korean or English, including spaces) + 1 image + up to 5 link buttons (vertical layout)
    * **Wide image**: Up to 76 characters of text (Korean or English, including spaces) + 1 image + up to 2 link buttons
    * **Wide item list**: 1 title with 3–4 list items (image + item) + up to 2 link buttons (horizontal layout). First item title: 25 characters; 2nd–4th item titles: 30 characters.
    * **Carousel feed**: Up to 6 items, each consisting of a title (20 characters), text (180 characters), image, and 2 link buttons (horizontal layout)
    * **Premium video**: A video uploaded to Kakao TV + header text (20 characters) + text (76 characters) + 1 link button
    * **Commerce**: A type that highlights product price and discount information. Title text (20 characters) + additional information text (34 characters) + up to 2 link buttons (horizontal layout)
    * **Carousel commerce**: A type that organizes product information in catalog format. Up to 6 items, each consisting of a title (30 characters), additional information text (34 characters), and up to 2 link buttons (horizontal layout). All images must have the same aspect ratio.
5. If there is an image, select the image. You must register the image before attaching it.
6. You can insert buttons.
7. Select the target audience type.
    * **Send to customers**: Sends to users who have consented to receive marketing communications from the advertiser. An 080 opt-out number must be registered.
    * **Send to friends**: Sends to all KakaoTalk channel friends.
8. If sending to customers, select the targeting type.
    * **M**: Sends advertising messages to all users who have consented to receive marketing communications.
    * **N**: Sends advertising messages to users who have consented to receive marketing communications, excluding channel friends.
    * **O**: Sends advertising messages to channel friends among users who have consented to receive marketing communications.
9. If sending to customers, set the 080 opt-out number.
    * You can use the 080 opt-out number configured in the sender profile, or enter one manually.
10. Select whether to configure a fallback message.
    * If a Brand Message fails to send, it can be resent as a text message.
11. Add recipients.
12. Click **Send** to send the message.

##### Brand Message Button Types

| Button Type | Description |
| --- | --- |
| Web link | Navigates to a mobile or PC web page. |
| App link | Launches an app using a custom scheme. Set the Android and iOS schemes separately. |
| Bot keyword | The button name is delivered to a counselor. |
| Message delivery | The button name and message body are delivered to a counselor. |
| Switch to consultation | Connects to a consultation chat. |
| Switch to bot | Invokes a chatbot. |
| Business form | Invokes the configured business form. |
| Add channel | Adds the sending channel. Can only be used in the last button position. |

<a id="email"></a>

#### Email

1. Select the message purpose.
    * If the message purpose is advertising, additional input is required.
        * The "(Ad)" phrase must be included at the beginning of the subject.
        * The sender's name, email address, phone number, and address must be displayed in the body.
        * An opt-out link must be included in both Korean and English, and technical measures to allow recipients to opt out must be implemented.
        * Users who have registered an opt-out will not receive advertising emails.
        * If you select advertising as the message purpose, a notification pop-up is displayed and you must configure the opt-out guidance text.
2. Enter the sender address. You can enter the sender's name and email address using the name format.
    * If you send using the format "Sender Name<sender@email>", the recipient will see the sender's name and email address.
3. Attach files by uploading them directly or by selecting registered files.
    * Up to 10 files can be attached, and each file must be 30 MB or less.
    * The total size of all attachments cannot exceed 30 MB.
    * You can attach up to 30 MB, but depending on the attachment limit policy of the receiving email system (gmail.com, naver.com, etc.), we recommend attachments that are 10 MB or less, as they may be rejected for exceeding the limit or result in a higher spam flagging rate.


##### Notes on Sending Advertising Emails

When sending commercial advertising emails or business promotional emails in accordance with the Telecommunications Network Act, you must comply with the following requirements. ([View related information from the Korea Internet & Security Agency](https://spam.kisa.or.kr/spam/cm/cntnts/cntntsView.do?mi=1061&cntntsId=1086)) <br>


1. Advertising emails must be sent only to recipients who have explicitly consented to receive them. If a dispute arises due to a violation of this rule, the responsibility lies with the sender of the advertising email.
2. The "(Ad)" phrase must be included at the beginning of the subject.
3. The sender's information — including the sender's name, email address, phone number, and address — must be displayed in the body.
4. The body must include a notice that allows recipients to easily express their wish to opt out or withdraw their consent.
5. Technical measures must be implemented so that recipients can easily select whether to opt out or withdraw their consent by clicking [Opt Out] or similar within the body. In this case, both the notice and the technical measures must be provided in Korean and English.

```
메일 수신을 원치 않으시면 [수신 거부]를 클릭하세요.
If you do not want to receive it, please click a [Unsubscription].
```

NHN Cloud provides the following technical measures for advertising emails to help you comply with the Telecommunications Network Act:

- Inserts the "(Ad)" phrase in the subject.
- Provides an opt-out feature in both Korean and English so that recipients can opt out.
- Does not send advertising emails to email addresses that have opted out.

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
2. If the message purpose is advertising, additional input is required.
    * Enter the representative contact number in the sending contact field.
    * In the consent withdrawal guide, enter how users can opt out of push messages in the app.
        * Example: Opt out: Settings > Notification Settings
3. Select the input type. If you select JSON as the input type, you must enter all content in JSON format.
4. Select whether to use HTML styling.
    * Using HTML styling allows HTML to be rendered on Android devices.
    * iPhone (iOS) does not support HTML styling.
    * If you send a message using HTML styling, you must write separate messages for Android and iPhone.
5. You can include buttons, images, and other elements in push messages to send them in various formats.
    * To properly display buttons and images in push messages received on a device, the SDK must be applied to the app.
        * [Go to Android SDK](https://docs.nhncloud.com/ko/nhncloud/ko/nhncloud-sdk/push-android/)
        * [Go to iOS SDK](https://docs.nhncloud.com/ko/nhncloud/ko/nhncloud-sdk/push-ios/)


<a id="button"></a>

#### Button

| Name | Description |
| --- | --- |
| Name | The name of the button |
| Type | The type of button: Reply (REPLY), Open App (OPEN_APP), Open URL (OPEN_URL), Dismiss (DISMISS) |
| Send button name | If the button type is Reply, you can set the send button name on iOS. |
| Link | The link to navigate to or launch when the button is pressed. Applies when the button type is Open URL. |
| Hint | A description of the button. |

<a id="type-of-buttons"></a>

#### Button Types
- Reply
    - Activates the direct reply feature.
    - When the user touches the send button, the user's input text is delivered to the action listener.
- Open App
    - Launches the app.
    - The full message is delivered via the action listener. You can implement features such as navigating to a specific page by including information in the message.
- Open URL
    - Launches the URL (https://...) or scheme (scheme://...) entered in the link field.
    - If a URL is entered, the web browser launches and loads that URL.
    - If a scheme is entered, the scheme predefined in the app is launched.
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
| Expand | Media expand feature; available on Android only. |

<a id="specify-media-files"></a>

#### Specify Media Files
- External
    - Downloads and uses the media file at the entered URL.
    - Android
        - To use HTTP on Android Pie or higher, you must configure <a href="http://docs.toast.com/ko/TOAST/ko/toast-sdk/push-android/#android-p">network-security-config</a>.
    - iOS
        - To use HTTP on iOS 9 or higher, you must configure ATS (App Transport Security) in the Info.plist file.
        - You must enter the actual file extension of the media file in the extension field. (Examples: jpg, png, mp4, wav, ...)
- Internal
    - Uses resources included in the app.
    - Android
        - Files must be added to 'res > drawable' in advance.
        - Since access is via resource identifiers, enter the file name without the extension in 'richMessage.media.source' when composing a message.
        - On Android, file names are used as resource identifiers, so files with different extensions cannot share the same file name.
          Supported image formats are png, jpg, and gif. (Video and audio media formats are currently not supported.)
    - iOS
        - Resources must be added in advance to the <a href="http://docs.toast.com/ko/TOAST/ko/toast-sdk/push-ios/#notification-service-extension">Notification Service Extension</a> project that generates rich messages.
        - Add the file or directory to the 'NotificationServiceExtension' project in XCode.
        - Verify that the file has been added correctly in 'Build Phases > TARGETS'.
        - Since access is via bundle resources, the full file name including the extension is required.
        - Enter the added file name in 'richMessage.media.source' when composing a message.

<a id="media-type"></a>

#### Media Types
- Image

| | Android | iOS |
| - | - | - |
| Supported formats | JPEG, PNG, GIF | JPEG, PNG, GIF |
| GIF animation | Not supported | Supported |
| File size | No limit | 10 MB |
| Recommendations | Landscape image with 2:1 aspect ratio recommended<br>Small: 512×256<br>Medium: 1024×512<br>Large: 2048×1024 | Landscape image recommended<br>Maximum size: 1038×1038 |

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
This feature is available on Android only. It specifies a large icon for the notification. The method for specifying the file is the same as for specifying media files.

| Name | Description |
| --- | --- |
| Location | Where it is located: 'REMOTE' or 'LOCAL' |
| Address | The address where the image is located; can be a URL, URI, etc. |

<a id="groups"></a>

#### Group
This feature is available on Android only. It assigns a group to a notification, and notifications with the same group key are displayed together.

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

- Only resources included in the app can be specified. (External URLs cannot be used.)
- Android
    - Resources must be added to the 'res > raw' folder in advance.
    - Since access is via resource identifiers, file extensions are ignored.
    - Works only on versions below Android Oreo.
- iOS
    - Resources must be added in advance as bundle resources in the app project.
    - Since access is via bundle resources, the full file name including the extension is required.