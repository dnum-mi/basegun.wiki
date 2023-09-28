This document explains in detail what are the 12 typologies of firarms chosen for the v1 classification of the Basegun project. It is intended for weapons experts to remove any ambiguity about whether a firearm belongs to a typology.

# Introduction

See [here](https://github.com/datalab-mi/Basegun/wiki/The-10-firearm-typologies-in-Basegun#introduction) for the definition of what are the typologies.


This document presents the 12 typologies in reverse alphabetical order to present the simplest typologies first.

# Semi-auto firearms modern military-style ("semi auto style militaire autre")
All semi-auto or auto rifles which:
- are military style (as opposed to hunting style)
- do NOT belong to one of the models which are similar to what was used during World Wars (see below "epaule semi auto style militaire milieu 20e" for more info)

Some examples: machine guns, submachine guns, semi-automatic rifles, ...

This typology is the only one where we can find a mix of hand guns and long guns, since submachine guns sometimes have folding stocks or no stock at all.


> _[UPDATE TO V0]_ This typology used to be grouped among with other semi-auto or auto long guns [in v0 in typology "other shoulder" (autre epaule)](https://github.com/datalab-mi/Basegun/wiki/The-10-firearm-typologies-in-Basegun#other-shoulder-autre-epaule). We decided to create a new typology for these firearms in v1 because we judged [it would improve the distinction of the algorithm](https://github.com/datalab-mi/Basegun-ml/wiki/Classification-training-v1).

<p><img src="https://user-images.githubusercontent.com/24997639/182350098-1653bfde-01a2-4eeb-b392-8b519516ef10.png" width="400px" />
<br/>
    <em>Military aspect semi-auto or auto rifle.</em>
</p>


# Revolver
Handgun with a cylinder.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182386517-ee2b55e9-93e8-451f-b355-2198aa389044.jpg" width="400px">
<br/><em>Example of cartridge revolver. Credits NRA National Firearms Museum</em>
</p>

> _[SPECIAL CASES]_ We do not distinguish the cartridge revolvers from black powder revolvers because the identification of the chimneys for the black powder seemed too complex for a general classification algorithm. This case will be dealt with in the future. The pepper-box revolvers, which could also be categorized as percussion handgun, are put in the "other gun" category.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182393894-8df9080f-6e18-44be-b737-7f28a4c74a75.jpg" width="400px">
<br/><em>Example of black powder revolver. The chimneys are the holes on the back of the cylinder. Credits NRA National Firearms Museum</em>
</p>

# Modern semi-automatic pistol ("pistolet semi-auto moderne")
Handgun with a classic modern pistol look with stock loading (glock, sig sauer). Modern pistols that do not have this type of profile, for example stockless Skorpions, are in the "other pistol" typology.

# Percussion / flintlock pistol ("pistolet a percussion silex")
Handgun displaying a flint hammer, percussion hammer, pin hammer or spinning wheel.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182416954-131b911f-b3cc-414a-9de6-91bd46f7b4de.jpg" width="400px">
<br/><em>A flint pistol. Credits NaturaBuy</em>
</p>
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182416250-2e6727e2-12a7-4e6e-839b-f5a7a1bc9533.jpg" width="400px">
<br/><em>A spinning wheel pistol. Credits French Army Museum</em>
</p>

> _[SPECIAL CASES]_ For percussion or pin firearms we only use examples where there is a hammer on the side of the weapon and which strikes from above. Indeed these hammers have a style quite similar to that of the flints which remains understandable for the ML model. The following types of percussion handguns are put in "other pistol": pistols with Cessier system, pepper-box revolvers, Flaubert parlor pistols.
<p>
    <img src="https://user-images.githubusercontent.com/24997639/156383930-f8c8d667-d829-4111-89e4-b612e2b3a639.jpg" width="400px">
<br/><em>A pepper-box revolver. Credits NaturaBuy</em>
</p>

# Semi-auto mid-XXth Century military-style ("epaule semi-auto style militaire milieu 20e")
All semi-auto or auto rifles which are military style (as opposed to hunting style) abd belong to one of the models which are similar to what was used during WWI or WWII:
- USM1
- GARAND
- M1 A
- SVT 38 et 40
- G 41/ G43 (GEWEHR 41,43)
- SKS/ M 21
- M 14/ M 305
Other models listed by our experts in firearms but much less common:
M 88,
AG M42 (AUTOMAT GEVÄR),
SSG 97 (TYPE SVD / FPK),
VZ 52,
SAFN 1949,
SPC-A4,
AG 42,
MLE 1944/1949/56,
M 1908,
NDM 85, 
LC CARBINE, 
MINI 14 RANCH RIFLE, 
MOUSQUETON A.M.D A.P. (MINI 14), 
MASTER 322, 
M25,
FERRET,
PETRA, 
HAKIM)


<p><img src="https://github.com/datalab-mi/Basegun/assets/24997639/14913dbe-b215-4dbf-b081-a2f13232726e" width="400px" />
<br/><em>A typical WWII carbine. Credits Basegun team.</em></p>

# Semi-auto hunting-style long guns ("epaule semi-auto style chasse")
All semi-auto or auto rifles which are military style (as opposed to hunting style)

> _[UPDATE TO V0]_ This typology used to be grouped among with other semi-auto or auto long guns [in v0 in typology "other shoulder" (autre epaule)](https://github.com/datalab-mi/Basegun/wiki/The-10-firearm-typologies-in-Basegun#other-shoulder-autre-epaule). We decided to create a new typology for these firearms in v1 because we judged [it would improve the distinction of the algorithm](https://github.com/datalab-mi/Basegun-ml/wiki/Classification-training-v1).

<p><img src="https://user-images.githubusercontent.com/24997639/182349419-ea6d97ba-9714-4cdb-aea9-a23afea3fbd8.png" width="400px" />
<br/><em>A typical hunting semi-auto carbine. Credits chassepassion.net</em></p>


# Bolt-action ("epaule a verrou")
Long gun (rifle or carbine) displaying a bolt mechanism. Bolt-action single-shot rifles are also included in this typology.
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182390910-87aa92f8-f903-437d-8f9d-801cc8056303.png" width="400px">
<br/><em>Example of bolt-action long gun</em>
</p>

It is preferrable to have the right profile of the firearm to distinguish this category since the bolt is often located on the right side.
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182390945-ea0bbbab-2ab2-4976-a55f-fc966194ea78.png" width="400px">
<br/><em>Left profile of bold-action carbine. It is very hard to see the bolt, especially with the scope.</em>
</p>


> _[SPECIAL CASES]_ The bolt-action rifles with military outlook are currently ignored due to their similarity with semi-auto military long guns.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182388677-8f1a5fb0-93d0-42e3-bcb8-e5bd7902ceff.png" width="400px" />
<br/><em>Exemple of military-looking bolt-action rifle. Credits Armurerie française</em>
</p>



# One-shot ("epaule a un coup")
Long gun (rifle or carbine) that can only fire one shot per barrel, AND does not have one of the following topology mechanisms: bolt, pump, percussion/flint, lever. It can have one or more cannons.
<p> 
<img src="https://user-images.githubusercontent.com/24997639/182379373-5bc01364-26f3-4bcb-bce5-81d694b95eda.jpg" width="400px">
<br/><em>Example of classical single-shot hunting rifle. Credits Naturabuy</em>
</p>


<p> 
<img src="https://user-images.githubusercontent.com/24997639/182379794-15992459-3a95-41f3-8e1c-23229ed28786.JPG" width="400px">
<br/><em>Example of classical single-shot carbine. Credits French Army Museum</em>
</p>

> _[SPECIAL CASES]_ This category should also include in the future centerfire exterior hammer weapons. Since the design of the hammer is similar to the flintlock/percussion categories we currently exclude them but this problem will be dealt with in the future [TODO]. Example below
<p>
    <img src="https://user-images.githubusercontent.com/24997639/156382998-c28e75c0-d634-4d11-95d9-bad04434a97c.jpg" alt="Example of external hammer central percussion long gun" width="400px">
<br/><em>Credits Musée d'Art et d'Industrie de St-Etienne</em>
</p>


# Pump-action ("epaule a pompe")
Long gun (rifle or carbine) displaying a pump mechanism.
We currently only handle pump-action long guns which have a design similar to hunting rifles.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182389058-33aac87c-3032-4206-be69-fa112d01420d.png" width="400px" />
<br/><em>Exemple of bolt-action rifle. Credits NaturaBuy</em>
</p>


Sometimes the pump system is not very visible which makes it harder to distinguish.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182390023-30b0b44e-1574-457d-a606-0933fe0d98be.png" width="400px" />
<br/><em>Exemple of bolt-action long gun where is pump is hardly visible. Credits NaturaBuy</em>
</p>


> _[SPECIAL CASES]_ The pump-action rifles with military outlook are currently ignored due to their similarity with semi-auto military long guns.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182346960-6400c670-43dc-4fed-b578-06e4f50066dc.png" width="400px" />
<br/><em>Exemple of military-looking pump-action rifle "Troy". Credits The Hunting Gear Guy</em>
</p>


# Percussion/flint long gun ("epaule a percussion silex")

Long gun (rifle or carbine) displaying a flint hammer, a percussion (/piston) hammer, a pin hammer or a spinning wheel.
It is preferrable to have the right profile of the firearm to distinguish this category since the mechanism is often located on the right side.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182393429-d8f09388-a240-42bf-924a-2eeedec09f55.JPG" width="400px" />
<br/><em>Exemple of percussion hammer long gun. Credits French Army Museum</em>
</p>

<p>
<img src="https://user-images.githubusercontent.com/24997639/182393281-eaec44e1-8a51-46dd-b20a-d5030d29a3e1.JPG" width="400px" />
<br/><em>Exemple of flint long gun. Credits French Army Museum</em>
</p>

<p>
<img src="https://user-images.githubusercontent.com/24997639/182393179-7346a5df-e8a1-4af4-8ec1-f048e2a37aaf.jpg" width="400px" />
<br/><em>Exemple of arabic style flint long gun. Credits French Army Museum</em>
</p>

> _[UPDATE COMPARED TO V0]_ This types of guns are much better recognized in v1 than in v0 since our algorithm was trained on more examples. See [here](https://github.com/datalab-mi/Basegun-ml/wiki/Classification-training-v1) for more information. 

# Lever-action ("epaule a levier de sous-garde")
Long gun (rifle or carbine) displaying a trigger lever mechanism. Single-shot rifles with lever action are also included in this typology.

# Other pistol ("autre pistolet")
Any handgun that does not fit into the revolver, modern semi-auto pistol, or percussion/flint pistol categories. Some examples: Thompson contender, derringer, rocket launcher, parlor pistols. This typology is difficult to handle because there is a large variation of designs of such guns.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182416342-ca5878c2-c0c1-4941-a832-5e9f42f2e016.jpg" width="400px">
<br/><em>Flaubert parlor pistol "pistolet de salon". Credits French Army Museum</em>
</p>

> _[UPDATE COMPARED
 TO V0]_ In v0 this typology also containes submachine guns ("pistolets mitrailleurs" in French), which are hand guns (or long guns with retractable cross) which can fire in semi-automatic or automatic mode, usually used in military contexts. In v1 now submachine guns are put together with military long guns in typology "semi auto style militaire autre".
<p>
    <img src="https://github.com/datalab-mi/Basegun/assets/24997639/a87a91fd-9853-4263-a541-51c14a45299d" width="400px">
<br/><em>Submachine gun UZI. Credits Basegun team</em>
</p>


