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

You can save frequently used messages or messages that require a consistent format as templates, and then use those saved templates when sending messages. For example, if you create templates for frequently used messages such as customer support, announcements, notifications, or marketing messages, you can send them by modifying only some information instead of writing the same content every time.

<a id="category"></a>

### Category
* First, select the root category and click **+ Add Category** to create a category.
* A category is created under the selected category.

<a id="template"></a>

### Template
1. Select the category to which the template belongs and click **+ Register Template**. You are taken to the template creation page, where additional settings for the selected message channel are displayed.
2. Complete the title, content, and the settings required by each message channel, and then click **Register**.

<a id="alimtalk-template"></a>

#### Alim Talk Template

An Alim Talk template must receive Kakao's review and approval after a registration request before it can be used.

* Supported message types include channel add, basic, supplementary information, and composite.
* Supported emphasis types include emphasized text, image, and item list.
* Select the type you want and create the template.

* Kakao Alim Talk guides
    * [[Alim Talk Creation Guide]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/content-guide), [[Alim Talk Review Guide]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/audit), [[Alim Talk Whitelist]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/audit/white-list), [[Alim Talk Blacklist]](https://kakaobusiness.gitbook.io/main/ad/bizmessage/notice-friend/audit/black-list)
* Sender profile/group
    * Select the sender profile or sender profile group to register the template under. If registered under a group, all sender profiles included in the group can use the template.
    * If the same template code exists in the sender profile and the group, the template registered under the sender profile takes priority for sending.
    * For sender profile groups, you cannot register templates using the "channel add" or "composite" message types.
* Template code/template name
    * You cannot register duplicate template codes or template names under the same sender profile or group.

* Template content
    * Alim Talk allows up to 1,000 characters regardless of language, including variables, URLs, spaces, and button names. If you include variables, write the template with the substituted content in mind as well.<br/> For detailed character count guidelines, see [Alim Talk Template Guidelines](https://docs.nhncloud.com/en/Notification/KakaoTalk%20Bizmessage/ko/alimtalk-overview/#_3).
    * Write variables in the format #{variable}. (Example: The package for #{Hong Gildong} is scheduled to be delivered today at (#{09:50}).)
    * When registering buttons, variables cannot be entered for the button name, but variables can be entered for the button URL. (Example: http://kakao.com/#{variable})
    * When registering button URLs, the url_mobile and url_pc links must include 'http://' or 'https://', and the scheme_ios and scheme_android links must be registered in the correct scheme format. Otherwise, template registration will fail.
* Security template
    * If security is enabled for a template, the message content is not exposed on devices other than mobile devices (the message "Please check on mobile" is displayed instead).
    * For general messages, the setting value may be changed during review. Templates for OTP, authentication codes, passwords, and credit information/grade change notifications must have security enabled.

<a id="alimtalk-template-button"></a>

#### Alim Talk Template Buttons
* You can register up to 5 buttons per template.
* Quick reply
    * Quick reply cannot use tracking shipment and plug-in types, and other types can be used the same as buttons.
    * You can use up to 10 quick replies per template. When quick reply is used, the number of buttons is limited to 2.

| Button Type | Description |
| --- | --- |
| Tracking Shipment | - Navigates to the courier's delivery tracking page.<br/> - Check the couriers that support the delivery tracking button and the invoice number patterns for each courier. [[Alim Talk Delivery Tracking Invoice Number Pattern Guide]](https://www.nhncloud.com/kr/support/notice/detail/1455)|
| Web Link | - Navigates to a mobile or PC web page.<br/> - URL links can be set as variables. |
| App Link | - Launches an app using a custom scheme.<br/> - You must set a separate custom scheme for Android and iOS. |
| Bot Keyword | - The button name is delivered to the agent.<br/> - If a channel that does not support consultation talk adds this button, Alim Talk sending is not available. |
| Message Delivery | - The button name and message body are delivered to the agent.<br/> - If a channel that does not support consultation talk adds this button, Alim Talk sending is not available. |
| Bot for Consultation | - Connects to consultation talk.<br/> - If a channel that does not support consultation talk adds this button, Alim Talk sending is not available. |
| Bot Transfer | - Invokes a chatbot.<br/> - If a channel that does not support consultation talk adds this button, Alim Talk sending is not available. |
| Add Channel | - Adds the channel that sent the Alim Talk. Can only be placed as the first button.<br/> - If the channel has already been added, it is not displayed to the recipient. |
| Image Secure Transmission Plugin | - Encrypts and transmits images containing sensitive information within the chat window.<br/> - Biz Plugin creation is required. [[Biz Plugin Guide]](https://business.kakao.com/info/talkbizplugin/) |
| Personal Information Use Plugin | - Collects consent to collect personal information required to provide a service without membership registration, within the chat window.<br/> - Biz Plugin creation is required. [[Biz Plugin Guide]](https://business.kakao.com/info/talkbizplugin/) |
| One-click Payment Plugin | - Allows users to purchase products within the chat window without switching screens.<br/> - The payment plugin does not support direct registration on the platform. Contact the [Kakao Customer Center](https://cs.kakao.com/helps?service=127&category=572&locale=ko) for assistance. |
| Business Form | - If a business form has been created and linked to the current channel, clicking the button invokes the configured business form.<br/> - Business form creation is required. [[Business Form Guide]](https://business.kakao.com/info/talkbizform/) |

<a id="template-inspection"></a>

#### Template Review
Template review and evaluation for Alim Talk is conducted directly by Kakao and is processed sequentially within 2 business days of the review request.

* Registering a template inquiry
    * If you have feedback to deliver to Kakao's review team before submitting a review request, enter the content in the inquiry field. Templates in the requested or approved status cannot have inquiries submitted. (Only templates in **Under Review/Rejected** status can have inquiries registered.)
    * Registered inquiries are added to the review results and are reviewed by the Kakao review team.
    * Inquiries about the purpose of the template and rejection reasons are added to the review results.
    * If a template is rejected, you can click **Register Inquiry** and **Edit** to request re-review.

<a id="template-status"></a>

#### Template Status
* When a template is registered, the status is updated in the following order: **Requested > Under Review > Approved/Rejected**.
* After registration, if a template remains in the same status for one year or has no additional sending activity, it transitions to **Dormant** status. For related guidelines, see [Alim Talk Template Guidelines](https://docs.nhncloud.com/en/Notification/KakaoTalk%20Bizmessage/ko/alimtalk-overview/#_3).

<a id="modify-templates"></a>

#### Edit Template
* Only templates in **Approved/Rejected** status can be edited.
* When an approved template is edited and review is complete, the existing template content is replaced with the edited content.
* The sender profile/group and template code cannot be edited.
* An edited template restarts the review process from **Under Review** status.

<a id="delete-templates"></a>

#### Delete Template
* Only templates in requested or rejected status can be deleted.
* A rejected template can be re-registered after **deletion**.
* A deleted template code can be reused.

#### Brand Message Template
Unlike Alim Talk templates, brand message templates do not go through a review process and can be freely created, edited, and deleted.

* Select a sender profile and register a template.
* Template codes are not entered by the user directly; instead, Kakao assigns a random identifier.
* Select a message type and write the content.
    * Supported message types: text, image, wide image, wide item list, carousel feed, premium video, commerce, carousel commerce
* You can register buttons.
    * Supported button types: web link, app link, bot keyword, message delivery, bot for consultation, bot transfer, business form, add channel
* You can register coupons.
* To attach an image, you must register the image first.

#### Public Alim Talk Template
Public Alim Talk templates are templates that Kakao creates, reviews, and publishes directly. They can be used by all businesses and are not tied to a specific sender profile. Since they are already Kakao-reviewed, they can be used for sending immediately without a separate review request.

* Automatic registration
    * When a sender profile is registered, public Alim Talk templates are automatically synchronized and displayed in the console. After that, when new public templates are published on Kakao, they are periodically synchronized automatically.
    * Public Alim Talk templates are automatically categorized under the **Kakao** category. This category is created and managed by the system, so users cannot edit or delete it directly.
* Usage restrictions
    * Public Alim Talk templates are managed by Kakao and cannot be edited or deleted in the console.
    * Public Alim Talk templates cannot be moved to a general category, and general templates cannot be moved to the **Kakao** category.
* Sending
    * Because public Alim Talk templates are not tied to a specific sender profile, you must select the sender profile to use when sending.
    * At least one active sender profile must be registered.
    * Since review is already complete, you can send immediately without waiting for review.