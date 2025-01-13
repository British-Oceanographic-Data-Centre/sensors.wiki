---
title: CV curation process
---
Most of the selected lists that are in use by the Sensor Management System are managed in a separate application - the **Controlled Vocabulary (CV)**.

![image](uploads/eb6663984b2c6ff04dbcf9cfde2fcac0/image.png)

There is a central CV instance https://sms-cv.helmholtz.cloud/ for all of the public SMS instances.

Lists with controlled vocabulary are currently available for the following entries in the SMS:

- action types
- aggregation types
- compartments
- contact roles
- countries
- device/platform types
- manufacturers (device/platform)
- measured quantities
- sampling media
- site types
- site usages
- software types
- status (device/platform)
- units (measured quantity/resulution)

To make it simple to start the process of adding new entries, users of the sms have the option to suggest new entries.

You find a small framed **plus** icon next to the selection field:

![image](uploads/baac2a80a04fca4c32fb6bafaa1c7a8d/image.png)

When clicking on it, then there opens a dialog where you can add some information about the new entry that you need or want to add.

![image](uploads/bd1ebe0e92902afa237483f7ee5121c6/image.png)

You can give information for various fields (these fields vary depending on the type of entry):

| Field | Explanation |
|-------|-------------|
| Term | This is the most important field as this is the name that will be used & shown later in the Sensor Management System. |
| Definition | If you have a dedicated definition for your entry you can add it here. |
| Provenance | In general we want to use terms & definitions based on existing systems or definitions. If there is something like this already, then feel free to add it here. Values that we currently use here are NERC, or ODM2 that helps us pointing to other vocabularies. |
| Provenance URI | If there is a dedicated link for the existing entry then you can add it here. For example http://vocab.nerc.ac.uk/collection/W08/current/CONT0002/ points to a definition of the owner role. |
| Category | You can add a tag here to group it with other terms. If you don't have any idea on what to put in there, then feel free to leave it empty. |
| Note for curator | If you want to let the curators know something, then this is the comment field. It can be helpful for the overall curation process. |
| Global provenance | We have some pre-defined provenance entries that can be selected there. |

Most important entries are the term, the note for the curator and - if already applicable - the provenance URI.

Once you submitted your new suggestion, the entry will be added with `pending` status to the CV.

It is now the task of one of the curators to check your new entry & decide if it is ready to be accepted - or if there are further changes needed. Curators will compare your suggestion by existing entries in the controlled vocabulary, as well as with other vocabularies in order to avoid duplicated entries & ambiguous definitions of terms.

To make that process more transparent we create an issue in the SMS-CV gitlab board for every submitted entry (https://codebase.helmholtz.cloud/hub-terra/sms/sms-cv/-/issues), so that there can be some discussion about the new suggestion.

In order to help the scientists in the curation process, we try to split the curation with support of various communities.

Some of the contact points (for further questions) can be found here:

| Community | mail address |
|-----------|--------------|
| UFZ | sms-curator@ufz.de |
| GFZ Hydrology | heiko.thoss@gfz-potsdam.de |
| KIT | sms-curator@lists.kit.edu |

If you are not affected by any of those communities, feel free to contact datahub-support@gfz-potsdam.de

## Provenance (or find the needle in the haystack)

We want to use terms & definitions based on existing relevant vocabularies or definitions. We want to give a small selection of provenances in which many common terms can be found. Unfortunately, there will always be terms that cannot be found there, then we are ready to add new provenances in consultation with you or to add the term using a syntax that is as fixed as possible (see next chapter)

| Provenance | web | topics |
|------------|-----|--------|
| CF standards | https://cfconventions.org/ | NetCDF, atmosphere, hydrosphere, ocean, cloud |
| NERC | https://vocab.nerc.ac.uk/ | Diverse vocabulary, SeaNet, BODC, ... |
| AMS | https://glossary.ametsoc.org/wiki/ |  |
| ODM2 | http://vocabulary.odm2.org/ |  |
| SensorML |  |  |
| Wikipedia | https://de.wikipedia.org |  |

## Guidelines for curation team

### The curation process

The curation team is in regular contact to develop best practices for adding new terms to the CV. To make the curation process more transparent for the user and to ensure a uniform approach when processing new entries, the process is presented here:

 1. Suggestion of **new entry** by user in SMS
 2. `automatically` created entry in the CV with the status "**pending**"
 3. `automatically` New Gitlab issues and **assigning person from curator team** and add labels
 4. One curator takes over the issue as **main curator**
 5. Curators can attach additional labels to the ticket
 6. **Discussion** and vote on a new entry in the issue -\> The entry can be edited in the repository by anyone, including the proposer, but this person cannot be the main curator or accept the new term themselves. However, they are welcome to leave helpful hints in the issue.
 7. Invite 'Second Eye'-curator for **review process** (not the same person who is main curator)

    The main curator will check the following:
    * Is it clear what it is about? (if not, he will ask the proposer)
    * Is there already an equivalent entry in the SMS? (if so, discuss which entry/term should be retained)
    * Does the spelling match the SMS style? (If not, suggest a correction)
    * Is this term already present and defined in other databases (controlled vocabularies & ontology data bases)? (if yes, copy the provenance uri, i.e. the link)
    * If possible, the other fields in the SMS CV should also be filled in by the main curator for this term
 8. Approve reviewed term' by 'Second Eye' -curator
 9. Main curator changes entry **status of the term** (Accepted, Rejected, etc.)
10. **Close Issue** by assigned curator