### All Requirements can be found here

Note: All requirements can have a custom one, which you have to understand it, but only bank requirement is not supported since it's gonna be have a lot of issues.

## Default Requirements
 
  which can be used at create-requirements at the moment.

| __Requirement__ | __Description__ |
|-----------------|-----------------|
| ```economy```        | economy system.   |

## Default Perks

  which can be used as a clan perks. or in the gui perks. at the moment.

| __Perk__ | __Description__ |
|-----------------|-----------------|
| ```members```        | allows you to have how many slots members you can have in a clan   |
| ```damage-increase```        | the damage would be increase by percentage of value   |

## Default Perk Requirements

  which can be used as a perk requirements in perk gui at the moment.

| __PerkRequirement__ | __Description__ |
|-----------------|-----------------|
| ```classclan```        | Own clans class type   |

## API's of Requirement & Perk

All of all requirement has a same api's use.  but for perk has kind of most same ip's

__Requirement's API__
There is 2 types of requirements currently available.

`PerkRequirement` and `Requirement`(this is global)

__Step 1.__

Create a class, and extends Requirement, if you are using kind of number requirement, use ProgressiveRequirement.

![Test Requirement](https://i.imgur.com/aTSBbFV.png)

make sure your clone() is not returning to null, and create a clone method, return as new YourRequirementClass(this)

example:

![Test Requirement 2](https://i.imgur.com/JXKkkYa.png)


__Step 2.__
Now you can register the requirement and choose of your requirement's type, or you can simply put both. depend on you.

![Add Requirement](https://i.imgur.com/lNPNtjH.png)

You saw the "test" that's gonna be your requirement's name. and the value is depending on your own value, string, integer, double. more example is in settings.yml/perks.yml

__Step 3.__
Now you can put your requirement's name in which type of requirement u add.

_-Step 4.__
Make sure things are working properly.

Any missed understand, you can watch the code's in my requirement's class.



__Perk's API__

perk's has only 1 type,

__Step 1.__
Create a class, and extends as Perk, implement method and fully review this how it's works.

![Test Perk](https://i.imgur.com/1joKEMM.png)

__Step 2.__
You can register the perk,

![Deadly Perk](https://i.imgur.com/KEAXNoC.png)

__Step 3.__
Now your perk is available, and before that, go to settings.yml, and find path `clans.perks` and add your new perk, watch full in settings.yml

_-Step 4.__
Make sure your custom perks is working, what you have to do.. you have to check if the clan has the perk..
you make it on your own method.
like this.

![Tutorial Perk](https://i.imgur.com/bXLeAcs.jpg)