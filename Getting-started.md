We recommend you to read the steps outlined below to ensure proper functioning of the app. The topics covered are:

- Discover new ERGs in the personal app
- Steps to register an Employee resource group (ERG)
- Steps to send a broadcast message for the intended audience
- Manage employee resource groups
- Manage group level settings for the groups that you own


## Employees or End-users

### Discover new ERGs in the personal app

The personal app has 1 tab associated with it:

 - Discover : Users will be able to "discover" all the ERGs registered within the organization as tiles in the tab

 [Screenshot for Discover tab]

 - You can discover relevant groups on the tab or search for them based on your topic of interest.

 [Screenshot for Discover with filters]

 - Click on any tile on the tab to 
    - Navigate to the corresponding team in Microsoft Teams for the ERG if the group type is Teams
    - or navigate to the external web link for the ERG if the group type is Other   

### Steps to register an ERG

1. You can register a new ERG by clicking on the 'New ERG request' at the top-left corner of the tab. On click, a task module as shown in the image below will be displayed.

[Screenshot of Add new ERG task module]

    The properties are described below:

     - Group Type : Denotes the type of the ERG group. You'll have two options
         -  Teams: The group will need to have a corresponding team in Microsoft Teams as a prerequisite before the group can be registered
         -  Other: This is for groups which are external to Microsoft Teams like SharePoint, Yammer etc. 
     - Image link : The http path of the image which you want to use for the cover image of the tile
     - Tags: Text snippets used to categorize the topic of the ERG. A maximum of 3 tags can be added with a maximum limit of 20 characters per tag
     - Location: The region to which the group belongs to
     - Search enabled : Enable this setting to allow your group to appear in the personal tab which displays all the groups. If set to false, the group will not be searchable and publicly seen in the tab

2. On click of 'Submit', if Search enabled setting is set to 'True'a notification will be sent in a team of people who are part of the Diversity and inclusion initiative in the organization. If it is approved, then the group is publicly available for others in the Discover tab. If the request is declined, then the group will not be registered in the app. If the Search enabled setting is set to false, no notification will be sent for approval. The group will be created but it will not be publicly available and will be accessed directly using the Teams or external link.

[Screenshot of Approval notification]

### Ask a question to the bot

1. As a user, you can ask a question to the bot. The bot will refer to the underlying Knowledge base and respond with an answer. Alongwith an answer, the response notification will also contain suggestive keywords auto selected based on the question asked. These keywords are auto suggested by the QnA maker service based on the keywords the user enters.

[Screenshot]

2. The notification sent by the bot will have a 'Share feedback' action button which on click, will allow you to submit feedback for the QnA pair or the app in general.

[Screenshot]

3. The Knowledge base will be enriched by the Group owners or the leadership team directly using the QnA maker service portal. CUrrently there is no provision to update the Knowledge base using the app

### Get pairing notifications if it is enabled by the Group owners or leadership

1. You will be randomly matched with other users for each ERG of type Teams, if the setting is enabled by the Group owers or the leadership.

2. Based on the set frequency, you will get teams noftifications in the personal app which contain the matching details like name of the group member, group name etc.
[Screenshot of pairing notifications]

3. The users will have the option of 
    - Setup a meeting with the person
    - Initiate a 1:1 chat or
    - Pause the metching notifications. You will be able to paise matches for all the groups you are a part of or for specific groups.
[Screenshot of pause option]

## D&I Leadership

### Steps to send a broadcast message

1. Navigate to the team and appropriate channel in which you want to pin the Communications tab. 

2. Click on the ‘+’ icon at the top of the channel. It will show you a list of Apps that are available for you to pin as a tab. 

3. Select 'Diversity and Inclusion' from the list and click on 'Add'.

4. In the resulting step you will the see the option to select the type of the configurable tab. Select 'Communications tab'.

5. Once the tab is pinned in the channel of your choice you will see two sections:
     - Draft messages: All the messages which you have saved as Draft will appear here.
     - Sent messages: All the messages which you have been sent before will appear here.

6. Click on 'New message' at the top of the tab to create a new broadcast message. On click, a task module as shown in the image below will be displayed.

[Screen shot of Create message task module]

 The properties are described below:
    - Title: The title of the message
    - Image link: The link of the image which you want to be displayed on the card
    - Body of message: The message which needs to be conveyed to the recipients 
    - Author: The name of the persopn who is creating the message 
    - Button title: The text which needs to be shown on the Call To Action button on the card
    - Button URL: The link which the users will be redirected to on click of the button

 The right section of the task module will dynamically change based on the details entered in the input fields

 [Screenshot]

 7. On click of 'Next', you will be able to select te audience of the message. You can either send it to specific people by selecting the names in the text box or you can choose to send the message to everyone. The message will be delivered as a Teams notification to the selected audience only if they have the personal app installed. If they have not installed it , the message will not be delivered to them

 8. You will have the option to Save the message as draft or Publish the message.
 [Screenshot]

 9. If you save the message as a deaft, it will appear under Draft messages section in the channel tab. On click of Publish, the message will be sent to the intended audience.

 10. For messages saved as draft, users will hev the option to edit, delete, clone or Publish the message. 

 11. You will be able to see the metrics of the no. of people who got the message and the no. of people who didn't get the message.


 ### Manage employee resource groups

1. Navigate to the team and appropriate channel in which you want to pin the Configurations tab. 

2. Click on the ‘+’ icon at the top of the channel. It will show you a list of Apps that are available for you to pin as a tab. 

3. Select 'Diversity and Inclusion' from the list and click on 'Add'.

4. In the resulting step, you will the see the option to select the type of the configurable tab. Select 'Configurations tab'.

5. Once the tab is pinned in the channel of your choice you will be able to see and manage all the groups registered in the app.

6. Users will have the following options
     - Override the Search enabled setting of each group. The setting selected on this tab will overide the group-level setting.
     - Ability to edit the details of a group or delete the group

[Screenshot]

7. The Knowledge base ID used to specify the QnA Maker service for the app can be configured from this tab


## D&I group owners

### Manage group settings

1. For every ERG that is of the type Teams, a corresponding team exists in Microsoft Teams.

2. Each team will have a tab that will let the group owners view and configure the group details

3. Group onwers will be able to configure if they want to enable the option of profile matching in thier teams and the matching frequency. The options for matching frequency are Weekly or Monthly.

4. Only Group owners will be able to configure these settings. The fields will be disabled for team members.

[Screenshot of the channel tab for Group owners]



