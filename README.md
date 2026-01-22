# susi_skill_data
This is the storage place for susi skills. It is for now a temporary solution for a wiki-like skill editing service that we want to create in the near future.

## Installation
This repository must be cloned along https://github.com/fossasia/susi_server to make it available to SUSI.AI.
The production platform of http://susi.ai will do a `git pull origin master` every minute. That means, every change will be available very soon.
> **Note for contributors:** 
> This repository does not directly contain skill files. 
> It acts as a data/configuration repository used by SUSI Server and SUSI CMS. 
> Skills are created and managed via the SUSI platform, and this repository stores
> structured models and metadata required by the system.

## Create a new skill
Creation of a new skill is easy, DO NOT PANIC!

### Learn the skill language
Read https://github.com/fossasia/susi_skill_cms/blob/master/docs/Skill_Tutorial.md.

### Write a new skill

To create a new skill, please choose "Create Skill" at https://susi.ai.

## License
All new skills shall be licensed under CC0 https://creativecommons.org/publicdomain/zero/1.0/deed.de 
We choosed this data because many skills may be similar to knowledge as published by wikidata.org which licenses it's data under CC0 as well.
If you take skill data from non-cc0 sources, you may do so but please also copy the license information.
