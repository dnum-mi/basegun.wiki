This document explains in detail what are the 10 typologies of firarms chosen for the classification of the Basegun project. It is intended for weapons experts to remove any ambiguity about whether a firearm belongs to a typology.

# Introduction

The scope of this classification is to be able to assign a typology to any firearm that can be fired by a standing human being. This does not include ammunition, all weapons ranging from French A2-2° to A2-18° classifications such as rocket launchers, tanks, missiles, fighter planes, etc.
These 10 typologies have **no legal reality. They do not come from conventions in the world of armaments or hunting**. They were chosen arbitrarily by the Basegun team in order to carry out the project in the most direct way. 
They are based above all on visual elements on the external appearance of the weapon which allow a non-expert person to distinguish them. These 10 typologies should also make it possible to narrow down the possibilities to ultimately know the legal category of the weapon, and if possible to know how to secure it.
These 10 typologies being purely visual, the identification of dummy or neutralized weapons is deliberately not taken into account.
This document presents the 10 typologies in reverse alphabetical order to treat the simplest typologies first.

# Revolver
Handgun with a cylinder. Modern revolvers as well as older black powder revolvers fall into this typology.

# Modern semi-automatic pistol ("pistolet semi-auto moderne")
Handgun with a classic modern pistol look with stock loading (glock, sig sauer). Modern pistols that do not have this type of profile, for example stockless Skorpions, are in the "other pistol" typology.

# Percussion / flintlock pistol ("pistolet a percussion silex")
Handgun displaying a flint hammer, percussion hammer, pin hammer or spinning wheel.

[ SPECIAL CASES ] For percussion or pin firearms we only use examples where there is a hammer on the side of the weapon and which strikes from above. Indeed these hammers have a style quite similar to that of the flints which remains understandable for the ML model. On the other hand, we prefer to exclude from the dataset the examples where we hit from below, for example this:
<p>
    <img src="https://user-images.githubusercontent.com/24997639/156383930-f8c8d667-d829-4111-89e4-b612e2b3a639.jpg" alt="Example for percussion firearm with hammer from under" width="400px">
</p>
<p>
    <em>Credits NRA National Firearms Museum</em>
</p>


# Bolt-action ("epaule a verrou")
Long gun (rifle or rifle) displaying a bolt mechanism. Bolt-action single-shot rifles are also included in this typology.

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
    <em>Example of classical single-shot carbine. Credits French Museam of Army</em>
</p>

[ SPECIAL CASES ] This category should also include in the future centerfire exterior hammer weapons. Since the design of the hammer is similar to the flintlock/percussion categories we currently exclude them but this problem will be dealt with in the future. Example below
<p>
    <img src="https://user-images.githubusercontent.com/24997639/156382998-c28e75c0-d634-4d11-95d9-bad04434a97c.jpg" alt="Example of external hammer central percussion long gun" width="400px">
</p>
<p>
    <em>Credits Musée d'Art et d'Industrie de St-Etienne</em>
</p>

# Pump-action ("epaule a pompe")
Long gun (rifle or carbine) displaying a pump mechanism.
We currently only handle pump-action long guns which have a design similar to hunting rifles.

[ SPECIAL CASES ] The pump-action rifles with military outlook are currently ignored due to their similarity with semi-auto military long guns.
<p>
<img src="https://user-images.githubusercontent.com/24997639/182346960-6400c670-43dc-4fed-b578-06e4f50066dc.png" width="400px" /></p>
<p>
    <em>Exemple of military-looking pump-action rifle "Troy". Credits The Hunting Gear Guy</em>
</p>


# Percussion/flint long gun ("epaule a percussion silex")
Long gun (rifle or carbine) displaying a flint hammer, a percussion hammer, a pin hammer or a spinning wheel.

# Lever-action ("epaule a levier de sous-garde")
Long gun (rifle or carbine) displaying a trigger lever mechanism. Single-shot rifles with lever action are also included in this typology.

# Other pistol ("autre pistolet")
Any handgun that does not fit into the revolver, modern semi-auto pistol, or percussion/flint pistol categories. Some examples: Thompson contender, derringer, rocket launcher. This typology is difficult to handle because there is a large variation of designs of such guns.


# Other shoulder ("autre epaule")
Any long gun that does not fit into the other long gun typologies, mostly semi-auto or auto rifles. Some examples: machine guns, semi-automatic rifles, ...
This typology is difficult to handle because there is a large variation of designs of such guns.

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