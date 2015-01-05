## Step1: New code

A plugin usually use some of Gephi's APIs. For example for a layout plugin, it will depend on LayoutAPI and GraphAPI. Gephi developers sometimes have to change existing APIs, and break compatibility with existing plug-ins. In that case, plugin developers have to update their code to make it work with the new version. This is not likely to happen on APIs marked as '''stable''' on the [http://gephi.org/docs/api/ API Index].

'''When an API is updated''', a message is sent on the [http://gephi.org/mailman/listinfo/gephi-plugins gephi-plugins] mailing-list and the '''API Changes''' section is updated on the API Index.

## Step2: Update specification version

The specification version is a version number given by the plugin developers in the module properties. Gephi uses specification versions to know when a plugin should be updated. For instance if a Gephi user has the plugin "SuperLayout" at version 1.1 and the 1.2 version is available on the website, Gephi will ask the user if he wants to update it.

So, before uploading a new version of your plug-in, '''<span style='color:#FF0000;'>always increment the Specification Version</span>'''.

Right click on your plugin and select Properties. On the "API Versionning" tab increase the number of the specification version.

## Step3: Upload on Gephi's website

![user_plugins_center](https://cloud.githubusercontent.com/assets/10409342/5621854/8af24802-9508-11e4-8a78-79dba635414e.png)

1. Go to http://gephi.org/plugins/
2. Log in with your login/password on the right. 
3. Click on "My plugins", then select the plugin you want to update, and select "Update NBMs".
4. Follow the instructions to upload the file.
5. Wait for and admin approval. You will receive a notification by email when it is published.