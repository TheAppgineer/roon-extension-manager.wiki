# Join the Extension Development Community
This page gives information about the inclusion of extensions in the repository and describes some features that might help in the development of extensions.

## The repository layout
The main elements of the repository are described in the [README.md](https://github.com/TheAppgineer/roon-extension-repository/blob/master/README.md#roon-extension-repository) file of the [roon-extension-repository](https://github.com/TheAppgineer/roon-extension-repository). Extension developers can apply their extensions for inclusion by creating a pull request.

The total extension repository that gets loaded by the Extension Manager can be constructed out of multiple repository files.

## Using local repository files
Those who want to integrate the Extension Manager into a Roon server or Roon endpoint device (aka integrators) might have a need to add some device specific extensions to the repository. Extension developers might have a need to test their extensions within the Extension Manager before releasing it to the public. These requirements can be met by using local repository files.

Local repository files should conform to the repository format as described above and should have the .json extension. These files should be placed in a `repos/` subdirectory that has to be created in the NPM_CONFIG_PREFIX directory (besides the node_modules directory; on Linux systems there is probably a `lib/` directory between the two). The repository files are loaded at the startup (or restart) of the Extension Manager and they can add extensions to already existing categories or they can add all new categories.

### @ Roon Labs Community
https://community.roonlabs.com/t/lets-develop-a-platform-for-extension-distribution/25371