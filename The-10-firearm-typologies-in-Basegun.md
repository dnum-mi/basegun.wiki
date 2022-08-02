This document explains in detail what are the 10 typologies of firarms chosen for the classification of the Basegun project. It is intended for weapons experts to remove any ambiguity about whether a firearm belongs to a typology.

# Introduction

The scope of this classification is to be able to assign a typology to any firearm that can be fired by a standing human being. This does not include ammunition, all weapons ranging from French A2-2° to A2-18° classifications such as rocket launchers, tanks, missiles, fighter planes, etc.
These 10 typologies have **no legal reality. They do not come from conventions in the world of gunsmiths or hunting**. They were chosen arbitrarily by the Basegun team in order to carry out the project in the most direct way. 

They are based above all on visual elements on the external appearance of the weapon which allow a non-expert person to distinguish them. These 10 typologies should also make it possible to narrow down the possibilities to ultimately know the legal category of the weapon, and if possible to know how to secure it.

**NOT HANDLED**
- dummy weapons (airsoft)
- air weapons (ex: Daisy models)
- neutralized weapons (former weapons which have been deactivated)
The reason these cases are not handled by the classification algorithm is because they visually look too similar to real weapons. Therefore, Basegun projet will rely on other cues to distinguish them in the future.

This document presents the 10 typologies in reverse alphabetical order to present the simplest typologies first.

# Revolver
Handgun with a cylinder.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182386517-ee2b55e9-93e8-451f-b355-2198aa389044.jpg" width="400px">
</p>
<p>
    <em>Example of cartridge revolver. Credits NRA National Firearms Museum</em>
</p>

> _[SPECIAL CASES]_ We do not distinguish the cartridge revolvers from black powder revolvers because the identification of the chimneys for the black powder seemed too complex for a general classification algorithm. This case will be dealt with in the future.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182393894-8df9080f-6e18-44be-b737-7f28a4c74a75.jpg" width="400px">
</p>
<p>
    <em>Example of black powder revolver. The chimneys are the holes on the back of the cylinder. Credits NRA National Firearms Museum</em>
</p>

# Modern semi-automatic pistol ("pistolet semi-auto moderne")
Handgun with a classic modern pistol look with stock loading (glock, sig sauer). Modern pistols that do not have this type of profile, for example stockless Skorpions, are in the "other pistol" typology.

# Percussion / flintlock pistol ("pistolet a percussion silex")
Handgun displaying a flint hammer, percussion hammer, pin hammer or spinning wheel.

<p>
    <img src="https://user-images.githubusercontent.com/24997639/182416954-131b911f-b3cc-414a-9de6-91bd46f7b4de.jpg" width="400px">
</p>
<p>
    <em>A spinning wheel pistol. Credits French Army Museum</em>
</p>
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182416250-2e6727e2-12a7-4e6e-839b-f5a7a1bc9533.jpg" width="400px">
</p>
<p>
    <em>A spinning wheel pistol. Credits French Army Museum</em>
</p>

> _[SPECIAL CASES]_ For percussion or pin firearms we only use examples where there is a hammer on the side of the weapon and which strikes from above. Indeed these hammers have a style quite similar to that of the flints which remains understandable for the ML model. On the other hand, we prefer to exclude from the dataset the examples where we hit from below or where the percussion mechanism is not well visible.
<p>
    <img src="https://user-images.githubusercontent.com/24997639/156383930-f8c8d667-d829-4111-89e4-b612e2b3a639.jpg" width="400px">
</p>
<p>
    <em>A percussion pistol with hammer from under. Credits NaturaBuy</em>
</p>
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182416342-ca5878c2-c0c1-4941-a832-5e9f42f2e016.jpg" width="400px">
</p>
<p>
    <em>A percussion pistol with hammer from under. Credits French Army Museum</em>
</p>


# Bolt-action ("epaule a verrou")
Long gun (rifle or carbine) displaying a bolt mechanism. Bolt-action single-shot rifles are also included in this typology.
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182390910-87aa92f8-f903-437d-8f9d-801cc8056303.png" width="400px">
</p>
<p>
    <em>Example of bolt-action long gun</em>
</p>

It is preferrable to have the right profile of the firearm to distinguish this category since the bolt is often located on the right side.
<p>
    <img src="https://user-images.githubusercontent.com/24997639/182390945-ea0bbbab-2ab2-4976-a55f-fc966194ea78.png" width="400px">
</p>
<p>
    <em>Left profile of bold-action carbine. It is very hard to see the bolt, especially with the scope.</em>
</p>


> _[SPECIAL CASES]_ The bolt-action rifles with military outlook are currently ignored due to their similarity with semi-auto military long guns.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182388677-8f1a5fb0-93d0-42e3-bcb8-e5bd7902ceff.png" width="400px" /></p>
<p>
    <em>Exemple of military-looking bolt-action rifle. Credits Armurerie française</em>
</p>


# One-shot ("epaule a un coup")
Long gun (rifle or carbine) that can only fire one shot per barrel, AND does not have one of the following topology mechanisms: bolt, pump, percussion/flint, lever. It can have one or more cannons.
<p> 
<img src="https://user-images.githubusercontent.com/24997639/182379373-5bc01364-26f3-4bcb-bce5-81d694b95eda.jpg" width="400px">
</p>
<p>
    <em>Example of classical single-shot hunting rifle. Credits Naturabuy</em>
</p>

<p> 
<img src="https://user-images.githubusercontent.com/24997639/182379794-15992459-3a95-41f3-8e1c-23229ed28786.JPG" width="400px">
</p>
<p>
    <em>Example of classical single-shot carbine. Credits French Army Museum</em>
</p>

> _[SPECIAL CASES]_ This category should also include in the future centerfire exterior hammer weapons. Since the design of the hammer is similar to the flintlock/percussion categories we currently exclude them but this problem will be dealt with in the future [TODO]. Example below
<p>
    <img src="https://user-images.githubusercontent.com/24997639/156382998-c28e75c0-d634-4d11-95d9-bad04434a97c.jpg" alt="Example of external hammer central percussion long gun" width="400px">
</p>
<p>
    <em>Credits Musée d'Art et d'Industrie de St-Etienne</em>
</p>

# Pump-action ("epaule a pompe")
Long gun (rifle or carbine) displaying a pump mechanism.
We currently only handle pump-action long guns which have a design similar to hunting rifles.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182389058-33aac87c-3032-4206-be69-fa112d01420d.png" width="400px" /></p>
<p>
    <em>Exemple of bolt-action rifle. Credits NaturaBuy</em>
</p>

Sometimes the pump system is not very visible which makes it harder to distinguish.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182390023-30b0b44e-1574-457d-a606-0933fe0d98be.png" width="400px" /></p>
<p>
    <em>Exemple of bolt-action long gun where is pump is hardly visible. Credits NaturaBuy</em>
</p>

> _[SPECIAL CASES]_ The pump-action rifles with military outlook are currently ignored due to their similarity with semi-auto military long guns.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182346960-6400c670-43dc-4fed-b578-06e4f50066dc.png" width="400px" /></p>
<p>
    <em>Exemple of military-looking pump-action rifle "Troy". Credits The Hunting Gear Guy</em>
</p>


# Percussion/flint long gun ("epaule a percussion silex")

Long gun (rifle or carbine) displaying a flint hammer, a percussion (/piston) hammer, a pin hammer or a spinning wheel.
It is preferrable to have the right profile of the firearm to distinguish this category since the mechanism is often located on the right side.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182393429-d8f09388-a240-42bf-924a-2eeedec09f55.JPG" width="400px" /></p>
<p>
    <em>Exemple of percussion hammer long gun. Credits French Army Museum</em>
</p>

<p>
<img src="https://user-images.githubusercontent.com/24997639/182393281-eaec44e1-8a51-46dd-b20a-d5030d29a3e1.JPG" width="400px" /></p>
<p>
    <em>Exemple of flint long gun. Credits French Army Museum</em>
</p>
<p>
<img src="https://user-images.githubusercontent.com/24997639/182393179-7346a5df-e8a1-4af4-8ec1-f048e2a37aaf.jpg" width="400px" /></p>
<p>
    <em>Exemple of arabic style flint long gun. Credits French Army Museum</em>
</p>

# Lever-action ("epaule a levier de sous-garde")
Long gun (rifle or carbine) displaying a trigger lever mechanism. Single-shot rifles with lever action are also included in this typology.

# Other pistol ("autre pistolet")
Any handgun that does not fit into the revolver, modern semi-auto pistol, or percussion/flint pistol categories. Some examples: Thompson contender, derringer, rocket launcher. This typology is difficult to handle because there is a large variation of designs of such guns.


# Other shoulder ("autre epaule")
Any long gun that does not fit into the other long gun typologies, mostly semi-auto or auto rifles. Some examples: machine guns, semi-automatic rifles, ...
This typology is difficult to handle because there is a large variation of designs of such guns.
> _[SPECIAL CASES]_ Folding stock guns fall into this category, although when the stock is folded they could look like "other handguns". [TODO]

3 examples of other shoulder:
<p><img src="https://user-images.githubusercontent.com/24997639/182349419-ea6d97ba-9714-4cdb-aea9-a23afea3fbd8.png" width="400px" /></p>
<p>
    <em>A typical hunting sem-auto carbine. Credits chassepassion.net</em>
</p>

<img src="https://user-images.githubusercontent.com/24997639/182350098-1653bfde-01a2-4eeb-b392-8b519516ef10.png" width="400px" />
<p>
    <em>Military aspect semi-auto or auto rifle.</em>
</p>

<img src="https://user-images.githubusercontent.com/24997639/182349676-52ebde60-7bc6-4b1c-90b8-c072cadf2a4e.png" width="400px" />
<p>
    <em>Automatic pistol which can be shouldered.</em>
</p>

<img src="https://user-images.githubusercontent.com/24997639/182348425-bedaa432-1043-4919-aea9-abfd3293b2f0.png" width="400px" />
<p>
    <em>A vary rare example of cylinder long gun. Credits littlegun.be</em>
</p>