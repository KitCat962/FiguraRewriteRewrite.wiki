Avatars are stored in `<minecraftDirectory>/figura/avatars`. You can get to this folder quickly via the <img src="./assets/png/figura_folder.png" height="15em"> button in the Figura Menu.<br>
A Figura Avatar consists of a named <img src="./assets/png/file_folder.png" height="15em"> folder containing an <img src="./assets/png/file_json.png" height="15em"> `avatar.json` file. That is everything needed for an avatar to appear in Wardrobe. *Figura cannot read `.zip` files. Unzip them.*<br>
\- <img src="./assets/png/file_folder.png" height="15em"> `avatars`<br>
\-- <img src="./assets/png/file_folder.png" height="15em"> `<AvatarName>`<br>
\--- <img src="./assets/png/file_json.png" height="15em"> `avatar.json`<br>

An <img src="./assets/png/file_json.png" height="15em"> `avatar.json` file is just a [renamed text file](./File%20Extensions.md) which contains [Avatar Metadata](./Avatar%20Metadata.md) in the form of a json object, but it can be empty. It's presence tells Figura that this folder is an Avatar.

Figura also looks for an image named <img src="./assets/png/file_texture.png" height="15em"> `avatar.png`. This will be used as the avatar's icon which will appear next to it's name in the Wardrobe.

\- <img src="./assets/png/file_folder.png" height="15em"> `avatars`<br>
\-- <img src="./assets/png/file_folder.png" height="15em"> `<AvatarName>`<br>
\--- <img src="./assets/png/file_json.png" height="15em"> `avatar.json`<br>
\--- <img src="./assets/png/file_texture.png" height="15em"> `avatar.png`<br>

Additional files go either in the same folder as the <img src="./assets/png/file_json.png" height="15em"> `avatar.json`, or within a <img src="./assets/png/file_folder.png" height="15em"> subfolder.
- All files with the extension <img src="./assets/png/file_lua.png" height="15em"> `.lua` will be treated as script files and executed when your avatar is loaded.
- All files with the extension <img src="./assets/png/file_bbmodel.png" height="15em"> `.bbmodel` will be treated as model files. The minimum BlockBench version supported is `4.0`.
- All files with the extension <img src="./assets/png/file_ogg.png" height="15em"> `.ogg` will be treated as sound files. They must be in Vorbis codec.

Stray <img src="./assets/png/file_texture.png" height="15em"> texture files in the avatar folder will not be loaded by Figura. For a texture to be loaded by Figura, it must be registered as a texture in a <img src="./assets/png/file_bbmodel.png" height="15em"> bbmodel file.

<img src="./assets/png/file_folder.png" height="15em"> Subfolders that begin with a period (`.`) are ignored by Figura when loading an avatar. For example, `.vscode`. Files that are not loaded by Figura are not accessible at all, so don't bother trying to get around the 100kb limit with this.