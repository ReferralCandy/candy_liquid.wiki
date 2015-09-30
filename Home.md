# ReferralCandy Liquid 

## Introduction

Liquid is an open-source, template language created by Shopify. ReferralCandy uses Liquid to enable you to insert dynamic content in emails and pages in your referral marketing campaign. 

For example, you might want to include each advocate’s name dynamically in the referral email. In the below example, "Amy" is the name of an advocate and you want to dynamically insert advocate’s names into emails: 

_"Hi Amy! You are awesome!"_

You can do this by using the first_name attribute of the 'advocate' object that is available in the referral email template: 

_"Hi {{ advocate.first_name }}! You are awesome!"_

## Basics of Filters & Tags

You can use all standard filters and standard tags listed in the Liquid for Designers documentation.

In addition, ReferralCandy provides a few additional filters and tags for your use:

| Filter | Description | Example  |
| --- |------------| -----------------------------------------------------------------------------|
| candy_image_url | Returns the URL of ReferralCandy-hosted images | {{ 'icons/censored.png' &#124; candy_image_url }} |
| t | Returns the translated string stored in "locales" folder based on the specified translation key | {{ "page.access_page.registration_form_header" &#124; t }} |


| Tag | Description |Example |
| --- |------------| -----------------------------------------------------------------------------|
|form | Returns the <form> html tag, see the specific page for details about the form tag usage within the page. | `{% form 'registration_form' %}
  ...
{% endform %}` |




Liquid objects list

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
referral_link
advocate 
A unique link given to each advocate when they are enrolled in your referral program. The referral_link object contains information about this unique link (we call this the referral link) of the advocate.



offer
advocate 
The offer object contains information about the friend offer that is given to the advocate to give to his friends
reward
advocate 
The reward object contains information about the specific reward that the advocate had earned. 
rewards
advocate
A list of rewards earned by the advocate. 

You can use 

{% for reward in rewards %} 
   ...
{% endfor %}

to access each earned reward. See reward for a list of reward information that you can use.
offer_setup
campaign 
The offer object contains information about the friend offer that you have configured for your referral campaign
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop
pending_referred_purcases
advocate
A list of purchases made by the advocate’s friends that count towards a reward, but are still within the review period.

You can use 

{% for referred_purchase in pending_referred_purchases %} 
  …
{% endfor %}

to access each pending referred purchase. See purchase for a list of purchase information that you can use.
referred_purchase
advocate’s friends
Purchase made by the advocate’s referred friend at your store. 




Liquid objects available to each page or email
Each email or page has different liquid objects that each are able to access. See the list below to determine what each page or email has access to: 
Referral Email 
Referral emails are sent to advocates to invite them to join your referral program. They encourage advocates to share your product with their friends.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
referral_link
advocate 
A unique link given to each advocate when they are enrolled in your referral program. The referral_link object contains information about this unique link (we call this the referral link) of the advocate.




offer
advocate 
The offer object contains information about the friend offer that is given to the advocate to give to his friends
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


Reminder Email
Reminder Emails are sent to advocates at fixed intervals to keep them updated on the latest offerings of your referral program. They also encourage them to share your product with their friends.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
referral_link
advocate 
A unique link given to each advocate when they are enrolled in your referral program. The referral_link object contains information about this unique link (we call this the referral link) of the advocate. 



offer
advocate 
The offer object contains information about the friend offer that is given to the advocate to give to his friends
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


Portal Access Page
The Portal Access Page explains what your referral program is about, and invites visitors to fill in their details to join your referral program.

Object
Scope
Description
offer_setup
campaign 
The offer object contains information about the friend offer that you have configured for your referral campaign
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


Forms
Description
registration_form
Form tag that allows you to embed a form into your page that visitors can use to register for your referral program

Portal Sharing Page
The Portal Sharing Page is a page specific to an advocate that contains the referral link and social media sharing buttons the advocate can use to share about your referral program. 

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
referral_link
advocate 
A unique link given to each advocate when they are enrolled in your referral program. The referral_link object contains information about this unique link (we call this the referral link) of the advocate. 
offer
advocate 
The offer object contains information about the friend offer that is given to the advocate to give to his friends
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


Friend Landing Page
The Friend Offer Landing Page is shown to an advocate's friend when they click on the advocate's referral link. It displays a Friend Offer coupon code that can be used at your store, and encourages the friend to start shopping.

Object
Scope
Description
offer
advocate 
The offer object contains information about the friend offer that is given to the advocate to give to his friends
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


Pending Reward Email 
The Pending Reward Email is sent to an advocate the moment ReferralCandy detects that a purchase is made through the advocate's referral link.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
campaign
campaign
The campaign object contains general information about your shop


Successful Reward Email
The Successful Reward Email is sent to an advocate when a referral they've made becomes eligible for a reward.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
reward
advocate specific reward
The reward object contains information about the specific reward that the advocate had earned. 
campaign
campaign
The campaign object contains general information about your shop


Ineligible Reward Email
The Ineligible Reward Email is sent to an advocate when a referral they've made (that was pending review) is cancelled, or when the associated purchase was returned.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
campaign
campaign
The campaign object contains general information about your shop

Private Portal Create Password Page
The Private Portal Create Password Page instructs advocates to create a password to gain access to their Private Portal Rewards Page.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
campaign
campaign
The campaign object contains general information about your shop


Forms
Description
set_password_form
Form tag that allows you to include a form in the page for the advocate to specify the password for their account

Private Portal Log-in Page
The Private Portal Log-in Page is a page unique to the advocate with a login form. Once they submit the correct email and password, they will be redirected to their Private Portal Rewards Page.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
campaign
campaign
The campaign object contains general information about your shop


Forms
Description
signin_form
Form tag that allows you to include a sign in form (with email and password fields) 

Private Portal Rewards Page
The Private Portal Rewards Page is where advocates configure their rewards settings, and view their referral activity history, as well as earned rewards.


Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
referral_link
advocate 
A unique link given to each advocate when they are enrolled in your referral program. The referral_link object contains information about this unique link (we call this the referral link) of the advocate. 
rewards
advocate
A list of rewards earned by the advocate. 

You can use {% for reward in rewards %} to access each earned reward. See reward for a list of reward information that you can use.
pending_referred_purcases
advocate
A list of purchases made by the advocate’s friends that count towards a reward, but are still within the review period.

You can use 

{% for referred_purchase in pending_referred_purchases %} 
  …
{% endfor %}

to access each pending referred purchase. See purchase for a list of purchase information that you can use.
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


Forms
Description
cash_rewards_option_form
Form tag that allows you to include a form that allows the advocate to choose how  they want the cash reward to be delivered.



Portal Messaging Preferences Page
The Portal Messaging Preferences Page is where advocates configure their preference for the frequency in which they receive emails sent on your behalf by ReferralCandy.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
campaign
campaign
The campaign object contains general information about your shop


Forms
Description
messaging_preferences_form
Form tag that allows you to include a form that allows the advocate to change messaging frequency 



Post Purchase Widget
The Post Purchase Widget shows up right after each advocate’s purchase, to encourage them to share your product with their friends.

Object
Scope
Description
advocate
advocate 
The advocate object contains information about the advocate 
referral_link
advocate 
A unique link given to each advocate when they are enrolled in your referral program. The referral_link object contains information about this unique link (we call this the referral link) of the advocate. 
offer
advocate 
The offer object contains information about the friend offer that is given to the advocate to give to his friends
reward_setup
campaign
The reward_setup object contains information about the referral reward that you have configured for your referral campaign
campaign
campaign
The campaign object contains general information about your shop


TODO: LIQUID OBJECTS (https://github.com/ReferralCandy/candy_liquid/wiki/Liquid-Variables-Cheatsheet#liquid-objects)