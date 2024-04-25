# The Proposal Process For Admins
_This is an interim process while the Committee works on better tooling._

_This page is addressing Admins directly..._

## Workflow
* Proposals are created as a Google Document in a Google Folder.
* Admins move Proposals through the process with status of; Committee Review --> Ready For Voting --> Approved / Rejected --> Funded. Admins keep everyone apprised of what stage it is in.
* Folders containing proposals will eventually be opened as "view only" for the public and linked to a Github Discussion on this repo.
* The [Proposal Status Google Sheet](https://docs.google.com/spreadsheets/d/1sjUgUnY_Ufw8RjfUFj5K2RM6gYC3XBRVu1iYXzD3cBQ/edit?usp=sharing) (view only) is available for anyone to see where a proposal is at in the process.

### Proposal Status Google Sheet -- Key
* **RFP Link** = if the proposal was in response to an RFP, a link should be listed here pointing back to the announcement on this Github repo Discussions.
* **Team** = the company or team making the proposal.
* **Category** = Area the proposal covers; RPC Nodes, Wallets, Indexers, Oracles, Relayers, etc. 
* **Summary** = a brief overview of the proposal
* **Proposal Link** = link back to the document in the proposal folder on Google Drive.
* **Discussion Link** = A link back to the Github Discussion in this repo.
* **$ Requested** = The amount in fiat, tokens, or stablecoins requested for the current calendar year.

### Terms
* **Team** = Company, team, project, dev-entrepreneur, shop. etc. The submitter/s of the proposal.
* **Admin** = Member of the Working Group responsible for shepherding proposals and RPPs through the process.
* **Private Committee Google sheet** = the Google sheet used to track reviews, voting, action items, and the budget by the Committee.

### Important Links
Will be pinned at the top of the private Working Group Telegram group. This includes the Proposal folder and Airtable Team CRM forms.

## 1. Initiate The Process (Proposal Pipeline)
* Regularly check the [IC_Requests Telegram Group](https://t.me/ic_requests) for requests to begin the process.
* Once a Team requests to begin, create a new Telegram group with the name "IC <> [Team Name]".
* Invite the primary contact who reached out in the IC_Requests Telegram group.
* Inside the Team Telegram group, send the links for the Airtable Team CRM forms. Instructions are in the **Proposal Process - Team** Wiki page. Ask the primary contact to let you know when this is complete in the Team Telegram group.
* Once the Team and Team Members are entered and the primary contact reaches out, add all Team Members to the Team Telegram Group.

## 2. Creating The Proposal
* In the Proposal folder under the "1. New" status folder, create a new folder.
    * This folder will include all Committee Members and Working Group members as editors. It will have a default permission of "viewable with link". Do not modify these standard permissions.
    * Name the folder with the Team name.
* Using the Airtable Team CRM, add all listed members via email address as editors on this folder.
* Go back to the base Infra Comm Proposals folder and locate the **Infrastructure Committee Proposal Template** Google Doc. Open the Doc.
* From the File menu, select "Make a copy". Select the newly created folder as the target and save. Close both documents.
* Make a copy of the share link for the folder.
* In the Team Telegram group, announce the share link with basic instructions to rename the file appropriately and fill out all sections. 
    * Inform the Team they can add any sections they feel are missing but try and fill out as many sections as possible.
* Inform the Team that the folder can contain other supporting documents or presentations.
* Ask the Team to announce in the Team Telegram group when the initial draft is ready for Working Group Review.

## 3. Working Group Review
### Before Review
* Once informed, you can move the folder from "1. New" to "2. Working Group Review".
* Let the other admins know this proposal is ready for Working Group Review in the Working Group Telegram channel.
* Review the proposal for completeness.
   * Think about what Committee Members might ask for and make comments for corrections, additions, or refinements.
   * If comments are made, ask the Team to address in the Team Telegram group.

### After Review
* Announce that the proposal is now in Committee Review in the Team Telegram group.
* Create a new Discussion in the repo Discussions of the Github repo announcing the new proposal with a link back to the proposal document (not the folder!).
* Add the proposal row on the **In Comm Review** tab of the public Proposal Status Google sheet;
    * Add the Team Name.
    * Add an applicable Category.
    * Add a succinct Summary.    
    * Copy the document share link (not folder link) into the Proposal Link column of the row.
    * Copy the repo Discussion link to the Discussion Link column of the row.
    * Enter the total budget requested in the "$ Requested" column of the row.
    * Optional: Link back the RFP the proposal was submitted for (in Github Wiki).

## 4. Committee Review
* Move the proposal folder from "2. Working Group Review" to "3. Committee Review".
* Copy the row from the **In Comm Review** tab of the public Proposal Status Google sheet to the **Ready to Review** tab of the private Committee Google sheet.
    * Ensure that each member has the review status drop down for that row.
* Announce the availability of a new item as ready to review in the Infrastructure Committee Telegram group.

### Reviewers Select Yellow - Feedback
_This denotes a Committee Member has questions or other feedback they want addressed_
* Inform the Team in that Telegram group there is feedback waiting for them to address.
* Once addressed, reset all Yellow statuses of Committee Members.
* Announce in the Infrastrucutre Committee Telegram group that the proposal is ready for review again.
* Repeat this process until all Committee Members have selected Reviewed (green).

### Reviewers Select Red - More Info
_This denotes a Committee Member is not satisified with the proposal overall and would like major revisions._
* Inform the Team in that Telgram group that one or more Committee Members would like them to revisit the proposal with the guidance provided.
* Once addressed, reset all Red statuses of Committee Members.
* Announce in the Infrastructure Committee Telegram group that the proposal is ready for review again.
* Repeat this process until all Committee Members have selected Reviewed (green).

### Reviewers Select Green - Reviewed
* Once all reviewers have selected Reviewed (green), the proposal is Ready to Vote.

## 5. Voting On Proposals
Once all voting members have marked a proposal Reviewed (green), the proposal should move to the Voting stage.

* Move the proposal row in the public Status sheet from the **In Comm Review** tab to the **Voting Tab**.
* Move the proposal row in the private Committee Google Sheet from **Ready For Review** to **Ready For Voting**.
    * Ensure that each member has the voting drop down for that row.
* Once all voting members have marked their choice, voting is complete.

### Rejected Proposals
If the proposal is rejected...

* Move the proposal row to the **Rejected** tab of the public Status Google sheet.
* Delete the row and voting dropdowns from the private Committee Google sheet.
* Move the proposal folder from the **4. Ready For Voting** folder to the **5. Rejected** folder

### Approved Proposals
If the proposal is accepted...

* Move the proposal row to the **Accepted** tab of the public Status Google sheet.
* Delete the row and voting dropdowns from the private Committee Google sheet.
* Move the proposal folder from the **4. Ready For Voting** folder to the **5. Accepted** folder

### Funded Proposals
TBD...
