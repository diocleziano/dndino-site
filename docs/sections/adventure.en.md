# Adventure

![Adventure Dashboard](../images/adventure/dashboard-en.jpg){ .img-hero }

The **Adventure** section is the organizational center of a campaign in DnDino. This is where the main structure of your work takes shape: the campaign title, its visual identity, the linked characters, sessions, places, shared images, maps, and quick access to combat.

!!! tip
    Think of the adventure dashboard as the **campaign headquarters**: it's not the place where you do every detailed task, but the place from which you can quickly reach all the truly operational areas.

This page explains the main flow:

- creating a new adventure
- editing and managing an existing adventure
- how the adventure dashboard works
- how the dashboard relates to the dedicated subpages

More specific areas, such as **Places**, **Concept Maps**, **Live Session**, **Characters**, **Images**, and **Maps**, are explored in their own dedicated pages.

## Shortcuts and linked characters

Click anywhere on a session row to open its details and edit title, DM notes and, for completed sessions, the interval. **Return to adventure** brings you here from Places; **Return to place** opens the linked place from a combat summary.

Removing a dashboard character does not delete its general sheet. If confirmations are enabled, DnDino asks before removal.

Only the GM controls Live for each device. Authorized Live resumes when Hero reconnects. For pairing, sheet updates and chat, see [Connecting Hero: a guide for the DM](hero-sync.md).

## What an Adventure Is For

In DnDino, an adventure is the main container for a campaign or narrative arc. It gathers, in one shared context:

- the characters linked to the campaign
- places and quests
- text sessions and live sessions
- shared images
- maps tied to places
- global concept maps
- combats that arise in places linked to the adventure

An adventure is therefore not just a record card: it is the point of entry into the operational side of the campaign.

## Where You Create an Adventure

Creation starts from the **adventure list**.

From there you can:

- create a new adventure with the `New` button
- create the very first adventure from the large central `Create an adventure` button when the database is still empty
- open an existing adventure by clicking its row
- edit an existing adventure
- clone an adventure
- delete an adventure

The list can also be sorted by:

- name
- creation date
- last modified

!!! note
    When you sort by **last modified**, DnDino doesn't look only at the adventure record itself. It also considers linked activity such as places, sessions, adventure characters, concept maps, and combats.

## Creating a New Adventure

When you open the creation form, DnDino presents the main campaign information.

The primary fields are:

- `Title`
- `Author`
- `Setting`
- `Short description`
- `Status`

The **Status** field uses a segmented control and lets you mark the adventure as:

- not started
- in progress
- completed

## Extended Description

Below the main information you also find a larger **Description** section.

This area is useful for recording a fuller presentation of the campaign, such as:

- the tone of the adventure
- the narrative context
- initial goals
- general notes for the Dungeon Master

The long description is not lost in the dashboard: if present, it can be reopened later from there as well.

## Cover and Adventure Images

In the form you can assign a **cover image** to the adventure. The cover is used as the representative image of the campaign in the main screens.

You can also add images in the **Adventure images** section. These images:

- stay linked to the adventure
- do not belong to a specific place
- can be shown quickly to players or to the DM from the dashboard

For each image you can manage:

- display name
- visibility for `Players`
- visibility for `DM`

## Editing an Existing Adventure

When you open an existing adventure for editing, the form is largely the same as the creation form, but it adds an extra section: **Adventure reset**.

Resetting does not delete the campaign structure. Instead, it clears the current play state. In particular it:

- removes all linked adventure characters
- deletes saved sessions
- returns places and quests to their initial state
- restores NPCs and monsters to full HP and clears their conditions
- resets prepared combats without deleting their structure

This is useful when you want to reuse the framework of a campaign or bring the adventure back to a clean state without rebuilding it from scratch.

## Cloning and Deletion

From the adventure list you can also:

### Clone an Adventure

Cloning creates a copy of the campaign through the internal duplication service. It is useful when you want to:

- start from a similar structure
- reuse a base setup
- create a variant of an existing campaign

### Delete an Adventure

When you delete an adventure, DnDino removes the main record and also starts cleaning up related resources. It also updates global character references so they no longer point to the deleted adventure.

## Opening the Adventure Dashboard

Clicking an adventure in the list takes you into its **dashboard**, which is the real operational center of the campaign.

The dashboard is organized as a panel-based screen:

- a top band with the adventure header
- two lower columns with cards for the various campaign areas

The order of the panels can be customized in the app settings.

## Dashboard Header

The top part of the dashboard gathers the essential information of the adventure:

- cover image
- title
- status
- short description
- setting
- author

If the adventure also has a long description, a dedicated button appears to open it in a popover without leaving the dashboard.

From here you can also enter **Edit** to return to the adventure form and update the data.

## Live Session

On an adventure page, open **Live Session** in the **bottom bar**, to the left of Hero. Click **Start** and confirm to begin a session for the current adventure.

If a session is already open, the control stays available even outside the adventure. You cannot start a second one in parallel. [Live Session guide](live-session.md#live-session-bottom-bar).

## Dashboard Panels

Below the header, the dashboard shows the main panels of the adventure.

At the moment, they are:

- `Places and Quests`
- `Characters`
- `Sessions`
- `Images`
- `Maps`
- `Concept Maps`
- `Statistics`
- `Metadata`

!!! tip
    From settings you can change both the order of the panels and which column they appear in on the Adventure Dashboard.

### Places and Quests

![Places and Quests panel](../images/en_dashavv_luoghiequest.png){ .img-shot }


This panel is the entry point to the places dashboard.

From here you can quickly see:

- total number of places
- total number of quests
- number of completed quests

It may also show quick access to:

- the last useful place
- the last useful combat

Opening this card takes you to the section that manages:

- places
- sub-places
- occupants
- place images
- maps
- interactive maps
- combats linked to places

This area is described in more detail in the dedicated **Places** page.

### Characters

![Characters panel](../images/en_dashavv_personaggi.png){ .img-shot }


The **Characters** panel shows the characters linked to the campaign.

Here you can:

- see already linked adventure characters
- add new ones
- heal them quickly with `Heal all`
- open their campaign-specific state

This section does not replace the base character sheet. Instead, it shows the campaign-specific layer, with contextual state, hit points, and conditions.

#### Character health and attendance {#character-health-attendance}

In the dashboard, **Alive**, **Unconscious** and **Dead** describe health and are read-only. The **Present/Absent** selector is separate and does not change HP or conditions. When setting up combat, **Add All** skips absent characters; you can still add them individually. The green **Live** badge means sync is active, not just that Hero is connected.

The difference between:

- base character sheet
- adventure character
- place character
- combat participant

is explained in more detail in the dedicated **Characters** page.

#### Hero details {#hero-details}

In the hero list, open **Details**. **Consumables** groups expendable class resources and spell slots. Hit Dice by class and fixed class features have separate sections.

When an unconscious hero has negative HP above the negative of their maximum HP, the panel shows successes and failures recorded in the active or paused encounter, up to three of each. The summary is read-only and disappears when the hero stabilizes, recovers, or dies.

### Sessions

![Sessions panel](../images/en_dashavv_sessioni.png){ .img-shot }


The **Sessions** panel gathers:

- text sessions
- live sessions
- notes
- summaries
- timeline entries

From here you can also create a new text session. Sessions therefore serve as both the narrative memory and operational record of the campaign.

This area is explored in more detail in the dedicated **Live Session** page and in the session workflows.

<!-- guide-coverage: MOD-014 MOD-028 MOD-029 MOD-030 MOD-065 -->

### Adventure Statistics

![Adventure statistics overview](../images/en_stastisticheavventura_1.png){ .img-shot }
![Adventure statistics charts](../images/en_stastisticheavventura_2.png){ .img-shot }
![Adventure statistics detail](../images/en_stastisticheavventura_3.png){ .img-shot }


The **Statistics** panel opens a dedicated window for reading the campaign's progress over time.

This view collects completed combats from the adventure, including combats completed outside a live session, and organizes them chronologically.

The main data can include:

- total number of combats
- average encounter duration
- average session duration
- average turn time for heroes and the DM
- defeated enemies
- adventure characters with the most damage dealt
- adventure characters with the most damage taken

History groups combats by **session**, with details opening in the same window and a return to statistics. Combats without a session remain separate.

Charts show damage dealt/taken per combat and session, combat counts per session, session duration and average turn time by session or combat. Session views use the **start date**: sessions on one day stay distinct and those crossing midnight are not split.

For damage, choose **All** or **By character** and toggle series in the legend. Each character's colors stay consistent between chart and summary.

Numeric values can be shown or hidden with the dedicated control, so you can choose between readability and detail. Charts can be scrolled horizontally and have independent zoom controls, letting you expand or compress one chart without affecting the others.

!!! note
    The main damage rankings focus on adventure characters. NPCs and monsters still matter in combat, but over a long campaign their weight would be too variable to remain useful.

### Images

![Images panel](../images/en_dashavv_immagini.png){ .img-shot }


The **Images** panel gathers the global adventure images, meaning those not tied to a specific place.

From here you can:

- add images
- browse them by pages
- show them quickly to players
- show them quickly to the DM

This is the right area for campaign-wide visual material that doesn't belong to a single place.

### Maps

![Maps panel](../images/en_dashavv_mappe.png){ .img-shot }


The **Maps** panel shows all maps linked to the places of the adventure.

Maps are not added directly here. They appear in the dashboard once they have already been linked to a place.

From this card you can:

- browse the adventure maps
- show them to players or DM
- open the related interactive map of the place, if present

This part is covered further in the dedicated **Maps** and **Interactive Maps** pages.

### Concept Maps

![Concept Maps panel](../images/en_dashavv_mappeconcettuali.png){ .img-shot }


The **Concept Maps** panel gathers the adventure's global concept maps.

From here you can:

- see how many concept maps exist
- open them quickly
- create a new one

Concept maps are useful for linking ideas, places, characters, and narrative relationships. They are covered in their own dedicated page.

### Metadata

If metadata display is enabled in settings, a technical panel also appears showing:

- the adventure ID
- creation date
- last modification date

This section is mainly useful for control, diagnostics, or advanced management.

## Relationship with the Subpages

The **Adventure** page is a general overview. From this point onward, the child pages go deeper into each specific operational tool.

The child pages of this guide will be:

- **Places and Quests**
- **Concept Maps**
- **Adventure Statistics**
- **Images**
- **Maps**
- **Interactive Maps**
- **Live Session**
- **Characters**

In practice:

- this page explains **how an adventure is created and structured** and how the Adventure Dashboard is organized
- the child pages explain **how each internal section is actually used**

## When to Use This Section

The Adventure section is the right place when you want to:

- create a new campaign
- define the cover, status, and description of the adventure
- resume work on an existing campaign
- enter the main dashboard
- start a live session
- quickly reach the campaign's places, characters, sessions, images, and maps
- review statistics and charts for completed combats
## Version 1.4 additions

The Adventure Dashboard now includes centralized image management.

From the image manager you can review images linked to the adventure and its places without duplicates, edit their display name, show them to players or the DM, share them through macOS, see where they are used, and enable or disable the `Interactive Map` and `Shadow Map` flags.

The Maps panel can also filter maps by all maps, interactive maps, and Shadow Map assets.
