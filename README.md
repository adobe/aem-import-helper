# AEM Import Helper

A helpful companion for importing your site to AEM.

### Features

- Run large [import](#import) jobs with AEM Import as a Service ([API docs](https://opensource.adobe.com/spacecat-api-service/#tag/import)).
- [Bundle](#bundle) your import scripts.
- [Import Crosswalk Content](#importing-content-into-AEM) to your AEM author.
- [Import DA Content](#importing-content-into-DA) to Author Bus.

## Install

Requires Node.js `>=22.15.0 <27.0.0` and npm `>=10.0.0 <12.0.0`. Tested on Node.js 22, 24, and 26 LTS.

Preferably as a dev dependency, but it can be used globally as well:

```
npm install @adobe/aem-import-helper --save-dev
```

## Prerequisites For Importing

Set your environment variables (either in your shell profile or in a `.env` file):

```
export AEM_IMPORT_API_KEY=your-import-api-key
```

Add an npm script entry to your Edge Delivery project's `package.json`:

```
"import": "aem-import-helper import"
```

## Usage
There are two types of imports, document based and AEM Authoring (xwalk) based. Please see the following sections for more information on each type.  

Both import types require a file that contains a list of all URLs to import, one per line. Create a file (named 'urls.txt') and add the URLs to this file.

### Document Based Imports

By default imports are doc based, simply provide the urls.txt file and the import.js file.

Execute the import via the following command:

```
npm run import -- --urls ./urls.txt --importjs tools/importer/import.js
```

The `import.js` file you provide will be automatically bundled and sent to the Import as a Service API, so referencing other local scripts (such as transformers) is supported.  Why are we bundling the import.js file? See the section below on [bundling multiple import scripts](#bundling-multiple-import-scripts) for more details.

Once complete, a pre-signed URL to download the import result (as a .zip archive) from S3 will be printed to the console that will contain the generated documents.


#### SharePoint upload

Optionally, the [m365 CLI](https://pnp.github.io/cli-microsoft365/) can be installed and configured to upload the import result to SharePoint.
You will need your `tenantId` and the `clientId` of a [Microsoft Entra application](https://pnp.github.io/cli-microsoft365/user-guide/using-own-identity/) (on your SharePoint) to setup the CLI:

```
m365 setup
m365 login
```

Copy a link from SharePoint to the directory you'd like to upload to. This can be done from the SharePoint web UI, via the "Copy link" button.
Your new link should take the following form: `https://example.sharepoint.com/:f:/r/sites/example/Shared%20Documents/destination-directory`

Once logged in to SharePoint with the `m365` CLI, pass the SharePoint link as a param to the aem-import-helper:

```
npm run import -- --urls urls.txt --sharepointurl https://example.sharepoint.com/:f:/r/sites/example/Shared%20Documents/destination-directory
```

Once the import job is complete, the import result will be downloaded from S3, extracted, and each document will be uploaded to the specified SharePoint directory.

## AEM Authoring (Crosswalk) Imports

To perform a Crosswalk import, you will need to provide additional parameters to the invocation.  The models, filters, and definition files are 
required. You must also specify the import `type` as `xwalk` and provide the `siteName` and `assetFolder`.


```
npm run import -- \
  --urls urls.txt \
  --importjs tools/importer/import.js \
  --options '{     
    "type": "xwalk", 
    "data": { 
      "siteName": "xwalk", 
      "assetFolder": "xwalk" 
    }  
  }' \
  --models ./component-models.json \
  --filters ./component-filters.json \
  --definitions ./component-definition.json
```

Once complete, a pre-signed URL to download the import result (as a .zip archive) from S3 will be printed to the console that will contain the generated documents.

### Importing content into AEM

Add the following npm script entries to your Edge Delivery project's `package.json`:

```
"aem-upload": "aem-import-helper aem upload"
```

`aem-upload`: Uploads content packages and associated assets to AEM.

### Authenticating with AEM

To authenticate with AEM, it is suggested to obtain a development token for your AEM environment. To do this,
visit the Developer Console in your AEM author environment via Cloud Manager. For details on accessing 
the Developer Console, see the [AEM as a Cloud Service documentation](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/implementing/developing/aem-as-a-cloud-service-developer-console.html?lang=en) and
[Developer Flow](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/generating-access-tokens-for-server-side-apis#generating-the-access-token) to learn how to generate an Access Token.

Once in the Developer Console:
1. Click on Integrations
2. Click on Local token
3. Click on Get Local Development Token

**NOTE: that the development token is only valid for 24 hours.**

You can store this token in a file on your local machine, or pass the token as a cli argument.
If you choose to store the token in a file, create a file and simply paste the token into the file and save it. 

```
--token </path/to/token.txt> OR <token>
```

### Uploading content to AEM

Run the following command to upload content package (JCR pages) and associated assets to your AEM author:

```
npm run aem-upload -- \
  --token token.txt \
  --zip /path/to/zip.zip \
  --asset-mapping /path/to/asset-mapping.json \
  --target https://author-p1234-e1234.adobeaemcloud.com
```

**Required:**
* **token**: Absolute path to the file containing the token generated from the AEM author environment, or the token value.
* **zip**: Absolute path to the content package ZIP file containing the JCR pages, generated by the importer tool.
* **target**: The target AEM author environment URL.
* **asset-mapping**: if `--skip-assets` is not provided or set to true, the asset mapping file is required to be the absolute path 
to the asset mapping file (`asset-mapping.json`), which contains mappings for asset urls and their corresponding JCR paths.

**Optional:**
* _output_ [default='aem-assets']: Absolute path to the output folder where the downloaded assets will be stored.
* _keep_ [default=false]: Keep the downloaded assets in the output folder after execution. Without it, the folders under
  the output folder that the asset download writes to (one per top-level DAM folder, e.g. `<output>/xwalk`) and the
  assets downloaded directly under `/content/dam` are deleted once the content package has been installed. If the output
  folder did not exist, it is deleted entirely. If some assets fail to upload, the content package is still installed,
  the downloaded assets are kept so the upload can be retried, and the command exits with a non-zero status.
* _skip-assets_ [default=false]: Skip uploading assets to AEM..
* _asset-mapping_: Only optional if --skip-assets is true.
* _images-to-png_ [default=true]: When true, converts downloaded image assets to PNG (except for JPEG, PNG, GIF, ICO, SVG, MP4) before upload.
* _local-assets_: Path to a local assets folder. When provided, assets are resolved locally by full DAM path before falling back to remote download for any missing files. The folder structure must mirror the DAM path (e.g., `<local-assets>/content/dam/site/image.jpg`).

Once the command is executed, the content package and associated assets are uploaded to your AEM author environment. The content package is installed and the assets are uploaded to the DAM.

Downloaded images, PDFs and MP4 videos are checked before they are saved: when the bytes are not that kind of file
(for example an error page, a bot-protection challenge or a soft-404 served with a 200 status), the asset is reported
as a failed download and is not uploaded, so it does not overwrite the asset in the DAM. A raster image is accepted in any recognised
raster format, as servers often serve WebP or AVIF for a `.jpg` URL, while SVG is accepted for `.svg` or `image/svg+xml`. Other image types, such as PSD or EPS, are not checked.
Assets copied from `--local-assets` are not checked.

## Importing content into DA

Add the following npm script entries to your Edge Delivery project's `package.json`:

```
"da-upload": "aem-import-helper da upload"
```

`da-upload`: Uploads content packages and associated assets to DA.

### Authenticating with DA

To authenticate with DA, it is suggested to obtain a an IMS access token for your DA environment. See the [IMS API reference](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/ims#fetching-access-tokens) to learn how to generate an Access Token.

You can store this token in a file on your local machine, or pass the token as a cli argument. If you choose to store the token in a file, create a file and simply paste the token into the file and save it.
```
--token </path/to/token.txt> OR <token>
```

### Uploading content to Author Bus

Run the following command to upload content (HTML pages) and associated assets to your DA env:

```
npm run da-upload -- \
  --token token.txt \
  --org myDaOrg\
  --site myDaSite\
  --asset-list /path/to/asset-list.json \
  --da-folder /path/to/da/folder \
  --output /path/to/download/folder
```

**Required:**
* **org**: The organization name for your DA project. This is the first part of your DA URL path (e.g., from `https://da.live/#/geometrixx/outdoors`, the org would be `geometrixx`).
* **site**: The site name within your organization. This is the second part of your DA URL path (e.g., from `https://da.live/#/geometrixx/outdoors`, the repo would be `outdoors`).
* **da-folder**: Absolute path to the `da` folder containing the HTML pages, as generated by the importer.
* **asset-list**: Absolute path to the asset list file (`asset-list.json`), which contains list of asset urls, and the site origin info.

**asset-list.json format:**
```json
{
  "assets": [
    "https://example.com/image1.jpg",
    "https://example.com/image2.png",
    "https://example.com/document.pdf"
  ],
  "siteOrigin": "https://example.com"
}
```

**Note**: Images and non-image assets are handled differently. Images are stored in page-specific shadow (.dot) folders, while non-image media (PDFs, docs) are stored in `shared-media` folders under each page's parent directory.

**Note**: Downloaded images, PDFs and MP4 videos are checked before they are saved: when the bytes are not that kind of file (for example an error page, a bot-protection challenge or a soft-404 served with a 200 status), the asset is reported as a failed download and is not uploaded to DA. A raster image is accepted in any recognised raster format (PNG, JPEG, GIF, WebP, AVIF, HEIF, BMP, TIFF, ICO, JPEG XL or JPEG 2000), as servers often serve WebP or AVIF for a `.jpg` URL, while SVG is accepted for `.svg` or `image/svg+xml`. Other image types, such as PSD or EPS, are not checked. Assets copied from `--local-assets` are not checked.

**Optional:**
* _token_: Absolute path to the file containing the IMS token for your DA environment, or the token value.
* _output_ [default='da-content']: Absolute path to the output folder where the DA content (pages, assets, etc.) will be stored.
* _keep_ [default=false]: Keep the downloaded assets and updated HTML locally after upload instead of cleaning up.
* _images-to-png_ [default=true]: When true, converts downloaded image assets to PNG (except for JPEG, PNG, GIF, ICO, SVG, MP4) before upload.
* _local-assets_: Absolute path to a local assets folder. When provided, the tool will first attempt to copy assets from this local folder. If assets aren't found locally, it falls back to downloading from `siteOrigin`. This is useful when:
  - HTML pages have local (relative) asset references
  - Assets are already available locally
  - You want to avoid re-downloading assets that you already have

When false, preserves original image formats and updates references with the original extension. 
Only use this option if you know your images are supported by DA.

**Using Local Assets:**

When using the `--local-assets` flag with a path to a local folder:

```
npm run da-upload -- \
  --org myDaOrg \
  --site myDaSite \
  --asset-list /path/to/asset-list.json \
  --da-folder /path/to/da/folder \
  --local-assets /path/to/local/assets/folder
```

The tool will:
1. Attempt to use assets from the local folder first
2. Fall back to downloading from origin website if assets aren't found locally
3. Upload all resolved assets to DA
4. Update HTML references as usual
5. Upload the updated HTML pages

Your `asset-list.json` in this case should reference assets **relative to the `--local-assets` folder**:
```json
{
  "assets": [
    "./hero/banner.jpg",
    "./team/john-smith.png",
    "/documents/brochure.pdf"
  ],
  "siteOrigin": "http://adobe.com"
}
```

**Example local assets folder structure:**
```
/path/to/local/assets/          <- This is your --local-assets folder
├── hero/
│   └── banner.jpg
├── team/
│   └── john-smith.png
└── documents/
    └── brochure.pdf
```

Once the command is executed, the HTML pages and associated assets are uploaded to Author Bus.

#### Asset Referencing Strategy

The tool handles images and non-image assets differently to optimize for DA/Edge Delivery Services:

**Images** (JPG, PNG, GIF, etc.):
- Stored in shadow folders alongside each page
- Referenced via `https://content.da.live/...` path.
- **Example**: Page `intro.html` → Image reference `https://content.da.live/aemysites/mySite/about-me/.intro/photo.jpg`

**Non-Image Media** (PDFs, other media etc.):
- Stored in a `shared-media` folder under the page's parent directory
- Referenced via Edge Delivery preview URL
- **Example**: PDF stored at `about-me/shared-media/resume.pdf` → Referenced as `https://main--mySite--aemysites.aem.page/about-me/shared-media/resume.pdf` inside `intro.html`.

**Upload Performance:**
The tool optimizes upload performance by processing assets within each page in parallel (up to 50 concurrent uploads), while respecting CDN's concurrent request limits.

```
Page 1 → Download Assets (parallel) → Upload Assets (max 50 parallel) → Upload HTML → 
Page 2 → Download Assets (parallel) → Upload Assets (max 50 parallel) → Upload HTML → 
Page 3 → ...
```

## Bundling Multiple Import Scripts

By creating a bundled version of your import script, it makes it compatible with the Import Service as all scripts are required to be in one js file.

Add a npm script entry to your Edge Delivery project's `package.json`:

```
"bundle": "aem-import-helper bundle"
```

Run the script:

```
npm run bundle -- --importjs tools/importer/import.js
```
