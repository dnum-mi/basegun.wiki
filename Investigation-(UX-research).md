From september to early december 2022

# Context
This project was born from a "call for ideation" initiated by the French Minitry of the Interior. Each year, this Ministry organises "TechMIUp", a time when all the people working for the Ministry can submit ideas of innovations which, according to them, would benefit the Minitry.
A policeman submitted the idea of Basegun, an app which would help the law enforcement forces to identify firearms based on pictures.
The [Direction du Numérique](https://www.interieur.gouv.fr/ministere/secretariat-general/direction-du-numerique) of the Ministry took the responsibility to develop an MVP of this idea, in collaboration with the Central Service of Weapons and Explosives ([SCAE](https://www.interieur.gouv.fr/Le-ministere/Secretariat-general/Service-central-des-armes-et-explosifs/Presentation-du-SCAE)), the service responsible for firearm regulation in France, who help with their firearms expertise.

# Project start
1 web developer and 1 data scientist were hired in the DNUM with the system ["Entrepreneurs d'Intérêt Général" (EIG)](https://eig.etalab.gouv.fr/defis/basegun/), a 10-month program of French government for hiring people with high technological skills, usually from the private sector.
The 2 EIG did not start coding the product immediately. They spent 3 monts making video calls and visiting people who needed this project or could bring help understanding its stakes :
* policemen from various cities
* [gendarmes](https://en.wikipedia.org/wiki/Law_enforcement_in_France) from various regions
* firearms analysis labs of law enforcement forces
* high-level officials in law enforcement forces
* firearms experts from the Ministry of Interior
* customs officers
* fingerprint collection expert from police
* people who might have large collections of photos of firearms. See [[Dataset]] for more info.

First of all, they tried to identify who were the main targets of Basegun product. Then, they tried to aggregate all the info collected in the interviews to see what were the problems to priorize solving using Basegun.

# Investigation result : Basegun users

Basegun addresses to the following users:
* non-investigating law enforcement forces [PRIMARY]
* investigating law enforcement forces (OPJ) [PRIMARY]
* firearm experts [SECONDARY]
* gunsmiths [SECONDARY]
* main public who possesses firearms [SECONDARY]

The first versions of Basegun will therefore **only address law enforcement forces**. The other users will be dealt with in the future.

## Non-investigating law enforcement forces
Also called "primo-intervenants". They can be found in [all types of law enforcement forces](https://en.wikipedia.org/wiki/Law_enforcement_in_France) in France:
* in gendarmerie, they are called "unité territoriale"
* in police, they are called "voie publique"
* they also exist in customs

They are the people who carry out the generic law enforcement forces : do patrols, answer the phole when someone calls 17. Therefore **they usually encounter firearms at random**. They are often in stressful situations when they need to act quickly. There are less knowledgeable people in this group about firearms than in the Investigating low enforcement forces (OPJ) group. When they are on mission, they are always in discussion with an OPJ on the radio. They need informations on the firearms they find so that they can inform the OPJ who can tell them what conduct to follow.

![schema-process-voie-publique](https://user-images.githubusercontent.com/24997639/183454223-b1738aeb-07db-423c-88a2-415b52013cec.jpg)

> We had very few interview of people from this group because we could not find enough volunteers. Thus, our understanding of this group might be biased.

## Investigating low enforcement forces (OPJ)
Also called "officiers de police judiciaire" (OPJ). Anyone from [all types of law enforcement forces](https://en.wikipedia.org/wiki/Law_enforcement_in_France) in France can pass a exam to become an OPJ and therefore be able to investigate.

They are the people who make investigations on cases. Usually they would know beforehand that there will be firearms during their mission, except when the initial goal was not about firearms (ex: finding guns at a drug dealer's place). Therefore they are usually well-prepared and are sometimes accompanied by firearm experts if the number of firearms is enough to justify them coming.
![schema-process-opj](https://user-images.githubusercontent.com/24997639/183454189-7fb79015-a745-4ec3-8bf5-9ed242c3be7b.jpg)

## Firearms experts
First of all, it is important to define what is a firearm expert.

## Gunsmiths
According to SCAE (French firearm regulation officers), gunsmiths could benefit from Basegun in the particular cases when they sell guns they have little experience of.

## Main public
In France, there are [4 legal categories of weapons](https://www.service-public.fr/particuliers/vosdroits/N287).
* A : for military, no civilian can possess
* B : need pass permit B "tireur sportif" and renew it
* C : need pass permit C "chasse" only once
* D : only need to be over 18 to possess

Basegun could help people who encounter a gun and wish to know the legal category to know if they can own it. For instance, it happens frequently that people find firearms of their deceased grandparents.

# Investigation result : Understanding the problems

The EIG gathered all the elements discussed in the interview to produce the following schemas.

Here are the concepts which came up in many interviews. The size and color of the bubble is relative to the number of times this idea came up.
![bubbles-concepts-interviews](https://user-images.githubusercontent.com/24997639/183446526-ae79f715-da1d-4c51-b626-b8b322e1281c.jpg)

Here is the risk matrix of all the irritants which occur in the process of firearm discovery by law enforcement forces, ranked by their impact and frequency.
![matrix-priorization-irritations](https://user-images.githubusercontent.com/24997639/183445043-27074fc2-ebd8-4928-bf05-e16602d29c74.jpg)


Based on these elements, they defined some KPIs to ensure Basegun app does solve these issues. See Experimentation page for the details.
