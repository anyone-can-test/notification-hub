<!-- pre-align:aligned sig=671bfe2d761c -->

<style>
.page__rnb .lst_rnb_item .rnb_item:first-of-type a {
    display: inline !important;
}
</style>
<h1>Template</h1>

**Notification > Notification Hub > Console User Guide > Template**


<span id="template"></span>

## Templates

You can save frequently used messages or messages that require a fixed format as templates, and use those saved templates when sending messages. For example, if you create templates for frequently used message formats such as customer support, announcements, notifications, or marketing messages, you can send messages by modifying only a few details without having to write the same content every time.

<a id="category"></a>

### Category
* First, select the root category and click **+ Add Category** to create a category.
* A category is created under the currently selected category.

<a id="template"></a>

### Template
1. Select the category to which the template belongs and click **+ Register Template**. You will be directed to the template creation page, where additional settings for the selected message channel are displayed.
2. Complete the title, content, and any settings required by each message channel, then click **Register**.

<a id="alimtalk-template"></a>

#### Alim Talk Template

Alim Talk templates must receive Kakao's review and approval after a registration request before they can be used.

* The message types available for registration are: Add Channel, Basic, Supplementary Information, and Mixed.
* The emphasis types available for registration are: Emphasized, Image, and Item List.
* Select the type you want and create your template.

* Kakao Alim Talk guides
    * [[Alim Talk Creation Guide]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/content-guide), [[Alim Talk Review Guide]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/audit), [[Alim Talk Whitelist]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/audit/white-list), [[Alim Talk Blacklist]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/audit/black-list)
* Sender profile/group
    * Select the sender profile or sender profile group to register the template under. If registered under a group, all sender profiles in the group can use that template.
    * If the same template code exists in both a sender profile and a sender profile group, the template registered under the sender profile takes precedence for sending.
    * For sender profile groups, templates cannot be registered with the "Add Channel" or "Mixed" message types.
* Template code/template name
    * You cannot register duplicate template codes or template names under the same sender profile/group.

* Template content
    * Alim Talk templates can be up to 1,000 characters, including variables, URLs, spaces, and button names, regardless of whether the text is in Korean or English. When registering with variables, write the template with the replacement content in mind.<br/> For detailed character count guidelines, see [Alim Talk Template Notes](https://docs.nhncloud.com/en/Notification/KakaoTalk%20Bizmessage/ko/alimtalk-overview/#_3).
    * Write variables in the format #{variable}. (Example: The package for #{Hong Gildong} is scheduled to be delivered today at (#{09:50}).)
    * When registering buttons, variables cannot be entered in button names, but variables can be entered in button URLs. (Example: http://kakao.com/#{variable})
    * When registering button URLs, the url_mobile and url_pc links must include 'http://' or 'https://', and scheme_ios and scheme_android links must be registered in the correct scheme format. Otherwise, template registration will not be possible.
* Security template
    * When a template is set as a security template, the message content is not displayed on devices other than mobile. (The message "Please check on mobile" is displayed.)
    * For general messages, the setting may be changed during review. Templates for OTP, authentication numbers, passwords, or credit information/rating change notices must have the security option checked.

<a id="alimtalk-template-button"></a>

#### Alim Talk Template Buttons
* You can register up to 5 buttons per template.
* Quick reply
    * Quick reply cannot use tracking shipment and plug-in types, and other types can be used the same as buttons.
    * Up to 10 quick replies can be used per template. When quick reply is used, the number of buttons is limited to 2.

| Button Type | Description |
| --- | --- |
| Tracking Shipment | - Navigates to the courier's delivery tracking page.<br/> - Check the couriers that support the tracking shipment button and the waybill number patterns for each courier. [[Alim Talk Delivery Tracking Waybill Number Pattern Guide]](https://www.nhncloud.com/kr/support/notice/detail/1455)|
| Web Link | - Navigates to a mobile or PC webpage.<br/> - The URL link can be set as a variable. |
| App Link | - Launches an app using a custom scheme.<br/> - You must set separate custom schemes for Android and iOS. |
| Bot Keyword | - The button name is delivered to the agent.<br/> - If a channel that does not support Consultation Talk adds this button, sending Alim Talk will not be possible. |
| Message Delivery | - The button name and message body are delivered to the agent.<br/> - If a channel that does not support Consultation Talk adds this button, sending Alim Talk will not be possible. |
| Bot for Consultation | - Connects to Consultation Talk.<br/> - If a channel that does not support Consultation Talk adds this button, sending Alim Talk will not be possible. |
| Bot Transfer | - Invokes a chatbot.<br/> - If a channel that does not support Consultation Talk adds this button, sending Alim Talk will not be possible. |
| Add Channel | - Adds the channel from which the Alim Talk was sent. This button can only be placed in the first button position.<br/> - If the channel has already been added, it is not displayed to the recipient. |
| Image Secure Transmission Plugin | - Encrypts and sends images containing sensitive information within the chat window.<br/> - A Biz Plugin must be created. [[Biz Plugin Guide]](https://business.kakao.com/info/talkbizplugin/) |
| Personal Information Use Plugin | - Collects consent for the collection of personal information required to provide the service without membership registration, within the chat window.<br/> - A Biz Plugin must be created. [[Biz Plugin Guide]](https://business.kakao.com/info/talkbizplugin/) |
| One-Click Payment Plugin | - Allows users to pay for products within the chat window without switching screens.<br/> - The payment plugin does not support direct registration on the platform. Contact the [Kakao Customer Center](https://cs.kakao.com/helps?service=127&category=572&locale=ko) for assistance. |
| Business Form | - If a business form has been created and linked to the current channel, clicking the button invokes the configured business form.<br/> - A business form must be created. [[Business Form Guide]](https://business.kakao.com/info/talkbizform/) |

<a id="template-inspection"></a>

#### Template Review
Alim Talk template review and inspection are conducted directly by Kakao and are processed sequentially within 2 business days of the review request.

* Registering a template inquiry
    * If you have comments to pass on to the Kakao reviewer before submitting the review request, enter them in the inquiry registration field. Templates in the Requested/Approved status cannot have inquiries submitted. (Only templates in **Under Review/Rejected** status can have inquiries registered.)
    * Registered inquiries are added to the review results, and the Kakao reviewer will check them.
    * Inquiries about the template's purpose and rejection reasons are added to the review results.
    * When a template is rejected, you can click **Register Inquiry** and **Edit** to request a re-review.

<a id="template-status"></a>

#### Template Status
* When a template is registered, the status is updated in the following order: **Requested > Under Review > Approved/Rejected**.
* After a template is registered, if it remains in the same status for 1 year or has no additional sends, it is switched to **Dormant** status. For related guidelines, see [Alim Talk Template Notes](https://docs.nhncloud.com/en/Notification/KakaoTalk%20Bizmessage/ko/alimtalk-overview/#_3).

<a id="modify-templates"></a>

#### Edit Template
* Only templates in **Approved/Rejected** status can be edited.
* When an approved template is edited and the review is complete, the original template content is replaced with the edited content.
* The sender profile/group and template code cannot be edited.
* An edited template goes through the review process again starting from the **Under Review** status.

<a id="delete-templates"></a>

#### Delete Template
* Only templates in Requested/Rejected status can be deleted.
* Rejected templates can be re-registered after **deletion**.
* Deleted template codes can be reused.

#### Brand Message Template
Unlike Alim Talk templates, brand message templates do not require a review process and can be created, edited, and deleted freely.

* Select a sender profile and register a template.
* The template code is not entered by the user directly; instead, Kakao assigns a random identifier.
* Select a message type and write the content.
    * Supported message types: Text, Image, Wide Image, Wide Item List, Carousel Feed, Premium Video, Commerce, Carousel Commerce
* You can register buttons.
    * Supported button types: Web Link, App Link, Bot Keyword, Message Delivery, Bot for Consultation, Bot Transfer, Business Form, Add Channel
* You can register coupons.
* To attach an image, you must register the image first.

#### Public Alim Talk Template
Public Alim Talk templates are templates that Kakao has created, reviewed, and made publicly available. They can be used by all businesses and are not tied to any specific sender profile. Since Kakao's review has already been completed, they can be used for sending immediately without a separate review request.

* Automatic registration
    * When you register a sender profile, public Alim Talk templates are automatically synchronized and displayed in the console. Thereafter, when new public templates are released by Kakao, they are automatically synchronized on a periodic basis.
    * Public Alim Talk templates are automatically classified under the **Kakao** category. This category is created and managed by the system and cannot be edited or deleted by users.
* Usage restrictions
    * Public Alim Talk templates are managed by Kakao and cannot be edited or deleted in the console.
    * Public Alim Talk templates cannot be moved to a general category, and general templates cannot be moved to the **Kakao** category.
* Sending
    * Because public Alim Talk templates are not tied to a specific sender profile, you must manually select the sender profile to use when sending.
    * At least one active sender profile must be registered.
    * Since the review has already been completed, you can send immediately without waiting for review.