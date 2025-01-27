# Welcome to the Java Logic Sim wiki!

... The home of all information about the logic sim, how to use it and how it works.

# Quickstart

If you just want to use the program, you can either download a build from the [release section]() (if I remember to add
one), or [build it from source](/Build.md). Once you acquired an executable copy of the logic sim, you can get started.
First things first, create an empty directory. This will be the place where the project files are stored. Next, you want
to run the program from this directory. For that you can simply execute following piece of shell/batch command:

```shell
java -jar logic-sim-X.X.X.jar
```

Replace `X.X.X` with the name of the version you downloaded/built. All of this requires you to have Java version >= 17
installed.

Now the logic sim main window should pop up on your screen, but before you can start creating your first new logic
blueprint, you may first want to rearrange the editor panels. To do so, simply drag them while holding down the left
mouse button at the top of the panel. My personal advice is to use the docking feature, but that's up to you. My
configuration looks something like this:

![Attributes top-left, blueprints bottom-left, node editor right](/images/simple_layout.png "Simple Layout")

Your view should look similar, except for the blueprint section. That is because I already created some blueprints in
this project. To create blueprints yourself, first add some inputs and outputs by pressing `Add Input`, or
`Add Output` respectively, add nodes in the editor, connect them up with links etc. When you are happy with the
result, press `Create Blueprint`. **WARNING**: this action is irreversible by now, so you can NOT edit the blueprint
contents or pin names/order afterward. Now your workspace contents get compiled into the blueprint format. Hurray, you
just created your first own blueprint! You can use it just like any other blueprint or attribute by selecting
`Add Node` in the node editor, and then selecting the blueprint.

The project saves automatically when closing the program, or manually by pressing `ctrl+s`. Before saving, it backups
the old project save, just in case something goes wrong while saving. If anything like this happens you can replace the
save file with the backup to restore the old contents. You can learn
more [about the file format](/Blueprint-File-Format.md) if you really want to.

For a more in depth user guide, take a look at [the how to use guide](/How-To-Use.md).
