# Recipes
## What are recipes ?
Pratos allows you to create automation ! Go in the section **Settings>Recipes** and click on _“New Recipe”._ to start writing a new recipe. The recipe generator uses _Blockly_ by Google. It allows you to write recipes using different blocks. Under this section you will find how to use original blocks but you can add others download specific Pratos Plugins.

Categories :
* [Homebridge](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#category--homebridge) 
   * [« Allumer ...» and « Éteindre ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#allumer-and-%C3%89teindre-blocks)
   * [« état de ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#%C3%A9tat-de-block)
   * [« température de ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#temp%C3%A9rature-de-block)
   * [« quand ... est ...» ](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#quand-est--block)
* [Pratos](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#category--pratos)
   * [« Pratos : ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#pratos--block)
   * [« OPTIONAME : ... {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#optioname---block)
* [Others](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#category--others)
   * [« Afficher ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#afficher-block)
   * [« date d’aujourd’hui»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#date-daujourdhui-block)
   * [« Toutes les ... millisecondes {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#toutes-les-millisecondes--block)
   * [« Supprimer intervalle ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#supprimerintervalle--block)
   * [« requête ... {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#requ%C3%AAte---block)
   * [« Tous les ... {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#tous-les---block)
   * [«le .../.../... à  ...:...:... {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#le--%C3%A0---block)
   * [« Après ... millisecondes {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#apr%C3%A8s-millisecondes--block)
   * [« Excuter ... {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#excuter--block)
   * [« Quand ... à vitesse ... reçoit des données {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#quand-%C3%A0-vitesse--re%C3%A7oit-des-donn%C3%A9es---block)
* [Object (JS)](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#category--object-js)
   * [« Objet(...)  »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#objet--block)
   * [« optional ... optional  ... »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#optional--optional---block)
   * [« return from Object »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#return-from-object-block)
   * [« ... before ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#-before---block)
   * [« delete ..  »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#delete---block)
## Blocks use :

### Category : Homebridge

#### « Allumer ...» and « Éteindre ...» blocks  

<img src="https://github.com/zCrin/pratos_doc/blob/master/turnOn.png?raw=true"  id="logo" alt="logo" height="30px" ><img src="https://github.com/zCrin/pratos_doc/blob/master/turnOff.png?raw=true"  id="logo" alt="logo" height="30px" > 

If homebridge is correctly configured, you can pick a switchable device in the list `OPTIONNAME`. 
You only have to choose the object name from the list and be careful not to change it in config.json of homebridge.

Remember in French _Allumer = Turn On_ and _Eteindre = Turn Off_
***
#### « état de ...» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/E1E6C140-F421-4298-9D17-20065C569F6A.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

This block is used to return the state of any object. The result can be found in the new variable __`state`__.

‼️ __don’t rename this variable and never use it outside the block__ ‼️ 

***
#### « température de ...» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/59C8E23E-74A5-4711-9B10-64C152BD7230.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Same as [« état de ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#%C3%A9tat-de-block) but only for thermometers and it will strip the Celsius degree symbol to output only a figure (number).
 
The result can be found in the new variable __`temp`__.

‼️ __don’t rename this variable and never use it outside the block__ ‼️ 

***
#### « quand ... est ...» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/4E5A369B-A271-4EF3-9A6E-0AEEF5AC0E70.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

This block is triggered by an event when a specific device state changes.

First argument is the device name and the second one is the new state (in French _Activé = On_ and _Désactivé = Off_ 
***
### Category : Pratos

#### « Pratos : ...» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/E5B1A0AB-F403-4B3E-BB9F-1FF95EC9FEA1.jpeg?raw=true"  id="logo" alt="logo" height="30px" >

You can pick from the list an action that Pratos will execute.

***

#### « OPTIONAME : ... {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/217C6F5A-290A-417A-AE7F-601C720C61DE.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Allows you to do something to a plugin (delete,activate,desactivate)

> At Pratos next reboot, this command will be run and to see the change, Pratos needs to reboot again (the change appears at the second reboot).

In the block you can add code that will be run after the changes is done.
***

### Category : Others

#### « Afficher ...» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/F2CE1876-3B25-48CF-80AB-EB6305938890.jpeg?raw=true"  id="logo" alt="logo" height="30px" >

Allows you to write in the console (in the file access.log) the content of a variable or a text, Object...

***
#### « date d’aujourd’hui» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/78A1D782-1EE3-48E9-8F82-0DB3730A8FD0.jpeg?raw=true"  id="logo" alt="logo" height="30px" >

returns the number of milliseconds elapsed since January 1, 1970 00:00:00 UTC.
To learn more about it : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now

***
#### « Toutes les ... millisecondes {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/35C0D9F8-158A-4DAF-B5FA-D55DEE6103B6.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Run code within the code every x milliseconds. Can be unset using the [« Supprimer intervalle ...»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#supprimerintervalle-block) block.

***
#### « Supprimer intervalle ...» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/C05F577D-BE34-4A18-A67F-874330A1C809.jpeg?raw=true"  id="logo" alt="logo" height="30px" >

Allows you to remove an interval set [« Toutes les ... millisecondes {}»](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#toutes-les--millisecondes--block) block.

***
#### « requête ... {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/B9630C36-DB6F-4A1A-A7C9-292248C416E6.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Allows you to make a request to an URI. _The first argument must be an Object_

You can learn more about this at https://www.npmjs.com/package/request

First, prepare an object with at least the URI you want to fetch and the method (POST, GET, PUT).

Then you will be able to find the answer in the in the new variable __`requestAnswer`__.

‼️ __don’t rename this variable and never use it outside the block__ ‼️ 

***
#### « Tous les  ... {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/D84C5467-2099-4040-8D9E-22918E9A7635.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Allows you to set a CronJob (an action that will be delayed). You can generate a cronjob using the website https://crontab-generator.org/ (use a space as command) and copy the five first “words” 
> Ex : `* * */5 * *` means every 5 days
Set the actions you want to be delayed in the block

***
#### «le .../.../... à  ...:...:... {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/56004198-1970-4211-9383-D4604FF2986B.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Execute an action at a specific datetime.
> Format : le Day/Month/Year à Hours:Minutes:Seconds

Set the actions you want to be delayed in the block

***
#### « Après ... millisecondes {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/7B388FFE-695B-4C30-A71E-8D7CC0555707.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Allows you to execute some code after x milliseconds.

Set the actions you want to be delayed in the block
***

#### « Excuter ... {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/D20EB9B2-2F6E-4F0E-A9A6-39833C81A339.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Allows you to execute a command and get its response in the __`réponse`__ variable and in case of an error, the __`erreur`__ variable will hold the answer.

‼️ __don’t rename those variables and never use them outside the block__ ‼️ 

⚠️ You must know what you are doing with this command, it can break Pratos server ⚠️
***

#### « Quand ... à vitesse ... reçoit des données  {}» block

<img src="https://github.com/zCrin/pratos_doc/blob/master/6EC935CE-0FC2-47DA-8BA7-B8AF803BC161.jpeg?raw=true"  id="logo" alt="logo" height="70px" >

Allows you to listen to a serial port of your Pratos server.
First parameter is the location of where to listen
> ex : `/dev/atty/ATM0`

The second argument is the transmission speed/baud rate (a wrong transmission speed will output unexpected characters)
> ex : `9600` for many Arduinos

You’ll find all the data in the new __`data`__ variable.

‼️ __don’t rename this variable and never use it outside the block__ ‼️ 

⚠️ An error might be output if something already listen to this device.
***
### Category : Object (JS)
#### « Objet(...)  » block

<img src="https://github.com/zCrin/pratos_doc/blob/master/4812EEDC-3FEC-4089-9F3A-FEEE8DF2E86D.jpeg?raw=true"  id="logo" alt="logo" height="40px" >

Allows you to declare a new Object.

First argument is not compulsory but can only be [« ... »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#before--block)

To learn more about Objects : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object
*** 
#### « optional ... optional  ... » block

<img src="https://github.com/zCrin/pratos_doc/blob/master/34C16303-BABA-4169-8822-4DD0F4B8A4EF.jpeg?raw=true"  id="logo" alt="logo" height="40px" >

Must be use in the [Objet(...) ](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#return-from-object--block) block.
First input and first argument can be empty (not both).
You can leave the second input empty and add another block like this one (« optional ... optional  ... ») if you want to add more property to an object.
If you don’t leave the second input empty don’t use this block again in the last argument.

***
#### « return from Object » block

<img src="https://github.com/zCrin/pratos_doc/blob/master/B7D62027-DFDC-4B47-8655-0E832EB87E15.jpeg?raw=true"  id="logo" alt="logo" height="40px" >

Returns the value of the element within an Object.

First argument must be an Object( or variable that can be an Object) and the second one must be this block [« before »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#before--block)

***

#### « ... before  ... » block

<img src="https://github.com/zCrin/pratos_doc/blob/master/A7402116-E1BC-49D8-A705-38B10B9AA541.jpeg?raw=true"  id="logo" alt="logo" height="40px" >

Must be use in the [return from object ](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#return-from-object--block) block.

First argument must be a String (text) or variable and the second one can (not compulsory) be another of this block ( before) or nothing. The idea is to go deeper in the Object so if `hello` is in `world` wich in the Object `test` we will use the Object Test and then we will use this block with `world` then another of this block with `hello` and nothing after.

***

#### « delete ..  » block

<img src="https://github.com/zCrin/pratos_doc/blob/master/3F33E8FA-53AC-447D-BDE4-3ACA1BF6B163.jpeg?raw=true"  id="logo" alt="logo" height="40px" >

delete an entry of an Object ( see https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/delete).

First argument should be the [« return from Object »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#return-from-object--block) block associated with a [« ... before  ... »](https://github.com/zCrin/pratos/wiki/Recipes-Wiki#-before---block) block 

***