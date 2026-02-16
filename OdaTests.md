**Note**: This project contains a demo testing utility that ensures vanilla compatibility by
running a specific set of demos after each commit. When forking this project to prepare a pull request,
this functionality will be unavailable by default to protect sensitive files.
You can restore this functionality by:

1. Fork and clone [OdaTest-Resources](https://github.com/odamex/odatests-resources) to get the PWADs.
2. Downloading [OdaTests](https://github.com/odamex/odatests) to get the encryption module.
3. Replacing the encrypted IWADs with your own set of encrypted IWADs.
   - **Note**: You'll also need to have both Python and the ["PyNaCl" Python module](https://pypi.org/project/PyNaCl/) installed. You can either run `pip install pynacl`, or download it manually.
   1. Go to where you extracted "OdaTests-v#.#.#.zip", and create a new folder "wads".
   2. Copy your personal versions of "doom.wad", "DOOM1.WAD", "DOOM2.WAD", "plutonia.wad", and "tnt.wad" into the "wads" directory. Ensure they have the following MD5 hash values for v1.9 of these IWADs:

      - doom.wad: `c4fe9fd920207691a9f493668e0a2083`
      - DOOM1.WAD: `f0cefca49926d00903cf57551d901abe`
      - DOOM2.WAD: `25e1459ca71d321525f84628f45ca8cd`
      - plutonia.wad: `75c8cf89566741fa9d22447604053bd7`
      - tnt.wad: `4e158d9953c79ccf97bd0663244cc6b6`
   3. Run `python .\secret.py genkey` in the folder you downloaded.
   4. Copy the output after `SECRET_KEY=` (it should be 45-characters long), create a new system environment Variable `SECRET_KEY`, and make the Value the key you copied.
      - **Note**: If you're using Windows, you'll need to restart.
   5. Encrypt using `python .\secret.py encrypt __iwadFILENAME__`. Run this command five times with your five IWADs.
   6. Take the five new BIN files (the ones with funny names like "gag.wad.bin"), and copy them into the "wads" folder of your local OdaTest-Resources repo you previously downloaded.
4. Make a commit of your forked OdaTest-Resources repo, and push it.
5. Create a new Release on your OdaTest-Resources repo page (in the right-hand "Releases" section). You might have to wait a minute or two, but GitHub should automatically attach a prepared ZIP named "odatests-resources.zip".
6. Go back to your main Odamex fork, click "&#9881; Settings", "&#10694; Actions" under the "Security" section, then "Actions".
7. You'll see two tabs, "Secrets" and "Variables". Go to the "Secrets" tab.
8. In the "Repository secrets" section, create a new repository secret with the following attributes:
<table>
<tr>
<th>Name</td>
<th>Secret</td>
</tr>
<tr>
<td><code>DEMOTESTER_IWAD_KEY</code></td>
<td>&lt;the SECRET_KEY from earlier&gt;</td>
</tr>
</table>

9. Now go to the "Variables" tab, and enter the following two "Repository variables":
<table>
<tr>
<th>Name</td>
<th>Secret</td>
</tr>
<tr>
<td><code>DEMOTESTER_DOWNLOAD_URL</code></td>
<td>&lt;Full URL to download the latest OdaTests release. Get this by going <a href="https://github.com/odamex/odatests/releases">here</a> and copying the URL of the most up-to-date attachment of "OdaTests-v#.#.#.zip".&gt;</td>
</tr>
<tr>
<td><code>DEMORESOURCES_DOWNLOAD_URL</code></td>
<td>&lt;Full URL of "odatests-resources.zip" that GitHub uploaded earlier.&gt;</td>
</tr>
</table>

The demo tester should now be ready to go. To verify it is working:

1. Go to the "&ogt; Actions" tab near the top of your main Odamex fork's page.
2. Under "**All workflows**", click "Windows".
3. Click a recent commit under "workflow runs".
4. In the left-hand pane, hover slightly to the right of "Build (Visual Studio)", and click the &#128472; icon that appears to re-do the compile job.
5. Once the build is finished, click the "Run OdaTests" section. You're looking for a section like:
   ```
   Ran 106 tests in 0.329s

   FAILED (failures=10)
   ```