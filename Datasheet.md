# RepoCleanup Data Sheet

## Project Overview

**Project Name:** RepoCleanup 
 
**Project Description:** RepoCleanup aims to enhance Github repository management with ML-driven issue labeling and spam detection.

**Data Owner:** RepoCleanup's Team

---

### Data Summary

**Dataset Name:**  
**Dataset Description**: Github issues data fetched with the Github API combined with publicly available spam data.  
**Source:** [Data Sources](https://github.com/mishasinitcyn/RepoCleanup-backend/wiki/Datasheet/#data-sources)  
**Last Updated:** 2024-06-19  
**Version:** V2  
___ 


## Data Attributes

| Attribute Name | Description       | Data Type | Example Value | Notes            |
|----------------|-------------------|-----------|---------------|------------------|
| id             | issue id          | int       | 2320286757    |                  |
| url            | issue url         | str       | https://api.github.com/repos/JosefNemec/PlayniteExtensions/issues/387 |         |
| author         | issue author      | str       | fm-117        |                  |
| title          | issue title       | str       | [IGDB Metadata] Some games cannot be found |  |
| body           | issue body text   | str       | When looking for metadata using the IGDB search dialog, some games don't show up in results, despite being available on IGDB website. **Examples** - Quake: Mission Pack 1 - Scourge of Armagon ([15760](https://www.igdb.com/games/quake-mission-pack-1-scourge-of-armagon--1)) - Quake: Mission Pack 2 - Dissolution of Eternity ([15759](https://www.igdb.com/games/quake-mission-pack-2-dissolution-of-eternity--1)) - Aperture Tag: The Paint Gun Testing Initiative ([21897](https://www.igdb.com/games/aperture-tag-the-paint-gun-testing-initiative)) - Penumbra: Requiem ([8945](https://www.igdb.com/games/penumbra-requiem)) - Penumbra: Necrologue ([28487](https://www.igdb.com/games/penumbra-necrologue)) I had the issue on GOG Galaxy too so it is most likely related to the IGDB API, although Playnite finds way more games than GOG. I don't know what is needed to identify a game and download its metadata from IGDB but if IGDB id is enough, a workaround would be to allow user to input the IGDB id in a field on the search dialog. |               |
| labels | issue labels | list[str] | bug |  |

---
## Data Sources
- [Github API](https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28)
- [UtkMl's Twitter Spam Detection Competition](https://www.kaggle.com/competitions/utkmls-twitter-spam-detection-competition/submissions)
- [KimDongH/spam_dataset](https://huggingface.co/datasets/KimDongH/spam_dataset)
- [UCIML SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
- [SMS Email Spam Data](https://www.kaggle.com/datasets/endofnight17j03/sms-email-spam-data)

---

## Data Usage

**Primary Use Case:** model training data