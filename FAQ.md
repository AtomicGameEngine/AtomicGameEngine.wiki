![](https://s16.postimg.org/po3hqgsid/frequentlyaskedquesitons.png)

### FAQ

TO-DO: Proper numbering system. Automatic index with links (anchors).

---

**1) I'm stuck. Where can I get help?**<br/>
If you've got any problems or questions about the Atomic Game Engine, please visit our [Q&A site](https://qa.atomicgameengine.com/questions). There, the whole community can see your question and will hopefully be able to help you out.<br/>
If you need to get ahold of the developers, they can be caught at times on the [gitter chat](https://gitter.im/AtomicGameEngine/AtomicGameEngine).

**In the C# solution in Visual Studio, red crosses are appearing in some folders, Resharper doesn't work**<br>
<p align="right">
![issuecapture](https://cloud.githubusercontent.com/assets/376203/20988696/a982a210-bc86-11e6-9c9d-5d0a133ed0a3.PNG)</p>
This happens because the hierarchy used to display the items doesn't exist in the .Shared folder. This shouldn't cause any major problems and it's just a harmless warning, but it causes Resharper and possibly other features and plugins to not work properly, in these cases it's easy to fix that simply by re-creating the hierarchy displayed in the .Shared folder. In the case of the project in the screenshot, you should right-click on the "AtomicNET.Shared" and select "Add > New Folder" in the popup menu, and simply type the name of the missing folders (with the X mark). More information: https://github.com/AtomicGameEngine/AtomicGameEngine/issues/1260