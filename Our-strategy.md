The original goal of Basegun is to provide the legal category of a firearm in France.

# What is a firearm ?
This may seem like a trivial matter.
You probably imagine something like this ?
![MP5 replica, credits wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1a/Mp5_4.JPG/800px-Mp5_4.JPG?20070804234425)

And probably, you would not be suspicious of the object in this picture ?
![A credit card-looking gun, called "trailblazer lifecard". Credits airsoft-factory.fr](https://airsoft-factory.fr/wp-content/uploads/2017/08/lifecard_22lr_05.jpg)

Yet, the first example is not a firearm, but the second is. This shows the difficulty of firearm identification

## Definition of a firearm
According to [Wikipedia](https://en.wikipedia.org/wiki/Firearm), "A firearm is any type of [gun](https://en.wikipedia.org/wiki/Gun) designed to be readily carried and used by an individual.[...]A firearm is a [barreled](https://en.wikipedia.org/wiki/Gun_barrel) [ranged weapon](https://en.wikipedia.org/wiki/Ranged_weapon) that inflicts damage on targets by launching one or more [projectiles](https://en.wikipedia.org/wiki/Projectile) driven by rapidly expanding high-pressure gas produced by [exothermic](https://en.wikipedia.org/wiki/Exothermic_reaction) combustion ([deflagration](https://en.wikipedia.org/wiki/Deflagration)) of a chemical [propellant](https://en.wikipedia.org/wiki/Propellant), historically [black powder](https://en.wikipedia.org/wiki/Black_powder), now [smokeless powder](https://en.wikipedia.org/wiki/Smokeless_powder)."

Quick summary:
* a firearm uses **pyrotechnics** to fire bullets
* a firearm must be carriable (this excludes machine guns, etc.)

## What looks like a firarm, but isn't
There is actually a whole range of objects which look like firearms, but aren't according to the above definition.

* Airsofts : these are objects which fire plastic balls, with low pressure under 2 Joules (kind of link paintball). They are very common in France and are considered as objects : anyone can buy them.
* Airguns : these are objects which fire metal balls using the pressure of gaz, the most common being C02. If the pressure is under 20 Joules are category D, if the pressure is above they are category C.
* Replicas : some brands like DENIX create imitations of firearms which are just objects, there is no mechanism inside.
* Neutralized firearms : former firearm which have been deactivated by an official neutralisation office (in France [Banc d'épreuve de St-Etienne](https://www.banc-epreuve.fr/neutraliser-arme/)). It is usually category C, depending on how old the neutralisation operation dates.

## What doesn't look like a firearm, but is
* All the hidden guns : hidden in a cane, in a pen, in a ring... These are out of range of Basegun perimeter.
* Exotic kinds of guns like "Le Gaulois", trailblazer lifecard, ...

# Legal classification of real firearms

As explained above, first one must determine when seeing a gun whether it is a real firearm or not.
When it is the case, [referring to the French legislation](https://www.service-public.fr/particuliers/vosdroits/F31877?lang=en), the legal category of a firearm depends:
* whether it's a hand gun or long gun
* whether it fires in automatic, semi-automatic or manual mode
* the number of munitions the firarm can hold
* for long guns, the total length or the firearm and the length of the barrel
* for long guns, whether it's pump-action, in this case whether the barrel is smooth or rifled
* whether it's a historic firearm before 1900

Based on these elements we made the following strategy.

## Step 1: identify the mechanism
The mecanism of a firearm is an objective, descriptive information which can help us to know:
* whether it's a hand gun or long gun
* whether it fires in automatic, semi-automatic or manual mode
* for long guns, whether it's pump-action
* whether it's a historic firearm before 1900

Therefore we created a [Machine Learning algorithm](https://github.com/datalab-mi/Basegun-ml) which analyses a picture of a gun and tries to guess its mechanism.
