# @capgo/capacitor-photo-library

Build your own photo gallery in your Capacitor app: list albums, page through photos and videos with thumbnails, or open the native picker without full library access.

<a href="https://capgo.app/?ref=plugin_photo_library"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-photo-library" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_photo_library">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_photo_library) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-photo-library` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-photo-library to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_photo_library) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_photo_library)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-photo-library/main/assets/github-social-preview.png" alt="@capgo/capacitor-photo-library for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Library access**: `checkAuthorization()` and `requestAuthorization()`, including limited access on iOS.
- **Albums and assets**: `getAlbums()` and `getLibrary()` with paging and optional videos.
- **Display URLs**: `getThumbnailUrl()` and `getPhotoUrl()` return URLs your WebView can show.
- **System picker**: `pickMedia()` with a selection limit, no library permission needed.
- **Platforms**: iOS and Android. iOS uses Photos and PhotosUI, Android uses MediaStore. Not available on web.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/photo-library/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-photo-library` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-photo-library@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-photo-library` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-photo-library
npx cap sync
```

## iPad full screen picker (`pickMedia`)

On iPad, iOS presents `PHPickerViewController` as a sheet by default, which does not cover the full screen. Set `pickMediaFullScreen` to present the system picker with `UIModalPresentationStyle.fullScreen` instead.

**Plugin configuration (applies to every `pickMedia()` call):**

```ts
// capacitor.config.ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    PhotoLibrary: {
      pickMediaFullScreen: true,
    },
  },
};

export default config;
```

After you change `capacitor.config.ts`, run `npx cap copy ios` or `npx cap sync ios` before rebuilding the iOS app so the native project loads the updated plugin configuration. Per-call `pickMediaFullScreen` on `pickMedia()` does not require this step.

**Per-call override (iOS only, overrides plugin configuration):**

```ts
const picked = await PhotoLibrary.pickMedia({
  selectionLimit: 5,
  pickMediaFullScreen: true,
});
```

Android ignores this option. When the per-call option is omitted, the resolved value comes from plugin configuration. When the resolved value is `false`, behavior stays the same as before (system default presentation on iPad).

## Usage

```ts
import { Capacitor } from '@capacitor/core';
import { PhotoLibrary } from '@capgo/capacitor-photo-library';

const { state } = await PhotoLibrary.requestAuthorization();
if (state === 'authorized' || state === 'limited') {
  const { assets, hasMore } = await PhotoLibrary.getLibrary({
    limit: 100,
    thumbnailWidth: 256,
    thumbnailHeight: 256,
  });

  const gallery = assets.map(asset => ({
    id: asset.id,
    fileName: asset.fileName,
    thumbnailUrl: asset.thumbnail
      ? asset.thumbnail.webPath ?? Capacitor.convertFileSrc(asset.thumbnail.path)
      : undefined,
    photoUrl: asset.file
      ? asset.file.webPath ?? Capacitor.convertFileSrc(asset.file.path)
      : undefined,
  }));

  console.log('Loaded', gallery.length, 'items. More available?', hasMore);
}

const picked = await PhotoLibrary.pickMedia({
  selectionLimit: 3,
  includeVideos: true,
});

console.log('User selected', picked.assets.length, 'items');
```

The native implementations cache exported files inside the application cache
directory. You can safely delete the `photoLibrary` folder under the cache if
you need to free up space.

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-file-picker`](https://github.com/Cap-go/capacitor-file-picker) ([docs](https://capgo.app/docs/plugins/file-picker/)) — Need more than Selecting user photos and videos from the device photo library (`pickMedia`)? `@capgo/capacitor-file-picker` includes this plus General document/file picking (`pickFiles`), folder picking (`pickDirectory`), MIME filtering, and HEIC-to-JPEG conversion.

### Complementary Capgo plugins

- [`@capgo/capacitor-media-saver`](https://github.com/Cap-go/capacitor-media-saver) ([docs](https://capgo.app/docs/plugins/media-saver/)) — Read/browse albums and photos with `capacitor-photo-library`; save photos, videos, and GIFs back to Camera Roll / Gallery with `capacitor-media-saver`.

<!-- capgo-related-plugins:end -->

## API

<docgen-index>

* [`checkAuthorization()`](#checkauthorization)
* [`requestAuthorization()`](#requestauthorization)
* [`getAlbums()`](#getalbums)
* [`getLibrary(...)`](#getlibrary)
* [`getPhotoUrl(...)`](#getphotourl)
* [`getThumbnailUrl(...)`](#getthumbnailurl)
* [`pickMedia(...)`](#pickmedia)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### checkAuthorization()

```typescript
checkAuthorization() => Promise<{ state: PhotoLibraryAuthorizationState; }>
```

Returns the current authorization status without prompting the user.

**Returns:** <code>Promise&lt;{ state: <a href="#photolibraryauthorizationstate">PhotoLibraryAuthorizationState</a>; }&gt;</code>

--------------------


### requestAuthorization()

```typescript
requestAuthorization() => Promise<{ state: PhotoLibraryAuthorizationState; }>
```

Requests access to the photo library if needed.

**Returns:** <code>Promise&lt;{ state: <a href="#photolibraryauthorizationstate">PhotoLibraryAuthorizationState</a>; }&gt;</code>

--------------------


### getAlbums()

```typescript
getAlbums() => Promise<{ albums: PhotoLibraryAlbum[]; }>
```

Retrieves the available albums.

**Returns:** <code>Promise&lt;{ albums: PhotoLibraryAlbum[]; }&gt;</code>

--------------------


### getLibrary(...)

```typescript
getLibrary(options?: GetLibraryOptions | undefined) => Promise<GetLibraryResult>
```

Retrieves library assets along with URLs that can be displayed in the web view.

| Param         | Type                                                            |
| ------------- | --------------------------------------------------------------- |
| **`options`** | <code><a href="#getlibraryoptions">GetLibraryOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#getlibraryresult">GetLibraryResult</a>&gt;</code>

--------------------


### getPhotoUrl(...)

```typescript
getPhotoUrl(options: { id: string; }) => Promise<PhotoLibraryFile>
```

Retrieves a displayable URL for the full resolution version of the asset.
If you already called `getLibrary` with `includeFullResolutionData`, you normally
do not need this method.

| Param         | Type                         |
| ------------- | ---------------------------- |
| **`options`** | <code>{ id: string; }</code> |

**Returns:** <code>Promise&lt;<a href="#photolibraryfile">PhotoLibraryFile</a>&gt;</code>

--------------------


### getThumbnailUrl(...)

```typescript
getThumbnailUrl(options: { id: string; width?: number; height?: number; quality?: number; }) => Promise<PhotoLibraryFile>
```

Retrieves a displayable URL for a resized thumbnail of the asset.

| Param         | Type                                                                            |
| ------------- | ------------------------------------------------------------------------------- |
| **`options`** | <code>{ id: string; width?: number; height?: number; quality?: number; }</code> |

**Returns:** <code>Promise&lt;<a href="#photolibraryfile">PhotoLibraryFile</a>&gt;</code>

--------------------


### pickMedia(...)

```typescript
pickMedia(options?: PickMediaOptions | undefined) => Promise<PickMediaResult>
```

Opens the native system picker so the user can select media without granting full photo library access.
The selected files are copied into the application cache and returned with portable URLs.

| Param         | Type                                                          |
| ------------- | ------------------------------------------------------------- |
| **`options`** | <code><a href="#pickmediaoptions">PickMediaOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#pickmediaresult">PickMediaResult</a>&gt;</code>

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

--------------------


### Interfaces


#### PhotoLibraryAlbum

| Prop             | Type                |
| ---------------- | ------------------- |
| **`id`**         | <code>string</code> |
| **`title`**      | <code>string</code> |
| **`assetCount`** | <code>number</code> |


#### GetLibraryResult

| Prop             | Type                             | Description                                                                                                                    |
| ---------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **`assets`**     | <code>PhotoLibraryAsset[]</code> |                                                                                                                                |
| **`totalCount`** | <code>number</code>              | Total number of assets matching the query in the library. `assets.length` can be less than this value when pagination is used. |
| **`hasMore`**    | <code>boolean</code>             | Whether more assets are available when using pagination.                                                                       |


#### PhotoLibraryAsset

| Prop                   | Type                                                          | Description                                                              |
| ---------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **`id`**               | <code>string</code>                                           |                                                                          |
| **`fileName`**         | <code>string</code>                                           |                                                                          |
| **`type`**             | <code><a href="#photoassettype">PhotoAssetType</a></code>     |                                                                          |
| **`width`**            | <code>number</code>                                           |                                                                          |
| **`height`**           | <code>number</code>                                           |                                                                          |
| **`duration`**         | <code>number</code>                                           |                                                                          |
| **`creationDate`**     | <code>string</code>                                           |                                                                          |
| **`modificationDate`** | <code>string</code>                                           |                                                                          |
| **`latitude`**         | <code>number</code>                                           |                                                                          |
| **`longitude`**        | <code>number</code>                                           |                                                                          |
| **`mimeType`**         | <code>string</code>                                           |                                                                          |
| **`size`**             | <code>number</code>                                           | Size in bytes reported by the OS for the underlying asset, if available. |
| **`albumIds`**         | <code>string[]</code>                                         |                                                                          |
| **`thumbnail`**        | <code><a href="#photolibraryfile">PhotoLibraryFile</a></code> |                                                                          |
| **`file`**             | <code><a href="#photolibraryfile">PhotoLibraryFile</a></code> |                                                                          |


#### PhotoLibraryFile

| Prop           | Type                | Description                                                                                   |
| -------------- | ------------------- | --------------------------------------------------------------------------------------------- |
| **`path`**     | <code>string</code> | Absolute path on the native file system.                                                      |
| **`webPath`**  | <code>string</code> | URL that can be used inside a web view. Usually produced by `Capacitor.convertFileSrc(path)`. |
| **`mimeType`** | <code>string</code> |                                                                                               |
| **`size`**     | <code>number</code> | Size in bytes if known, otherwise `-1`.                                                       |


#### GetLibraryOptions

| Prop                            | Type                 | Description                                                                                           |
| ------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------- |
| **`offset`**                    | <code>number</code>  | Number of assets to skip from the beginning of the query.                                             |
| **`limit`**                     | <code>number</code>  | Maximum number of assets to return. Omit to return everything that matches.                           |
| **`includeImages`**             | <code>boolean</code> | Include images in the result. Defaults to `true`.                                                     |
| **`includeVideos`**             | <code>boolean</code> | Include videos in the result. Defaults to `false`.                                                    |
| **`includeAlbumData`**          | <code>boolean</code> | Include information about the albums each asset belongs to. Defaults to `false`.                      |
| **`includeCloudData`**          | <code>boolean</code> | Include assets stored in the cloud (iCloud / Google Photos). Defaults to `true`.                      |
| **`useOriginalFileNames`**      | <code>boolean</code> | If `true`, use the original filenames reported by the OS when available.                              |
| **`thumbnailWidth`**            | <code>number</code>  | Width of the generated thumbnails. Defaults to `512`.                                                 |
| **`thumbnailHeight`**           | <code>number</code>  | Height of the generated thumbnails. Defaults to `384`.                                                |
| **`thumbnailQuality`**          | <code>number</code>  | JPEG quality for generated thumbnails (0-1). Defaults to `0.5`.                                       |
| **`includeFullResolutionData`** | <code>boolean</code> | When `true`, copies the full sized asset into the app cache and returns its URL. Defaults to `false`. |


#### PickMediaResult

| Prop         | Type                             |
| ------------ | -------------------------------- |
| **`assets`** | <code>PhotoLibraryAsset[]</code> |


#### PickMediaOptions

| Prop                      | Type                 | Description                                                                                                                                                                                                      |
| ------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`selectionLimit`**      | <code>number</code>  | Maximum number of items the user can select. Use `0` to allow unlimited selection. Defaults to `1`.                                                                                                              |
| **`includeImages`**       | <code>boolean</code> | Allow the user to select images. Defaults to `true`.                                                                                                                                                             |
| **`includeVideos`**       | <code>boolean</code> | Allow the user to select videos. Defaults to `false`.                                                                                                                                                            |
| **`thumbnailWidth`**      | <code>number</code>  | Width of the generated thumbnails for picked items. Defaults to `256`.                                                                                                                                           |
| **`thumbnailHeight`**     | <code>number</code>  | Height of the generated thumbnails for picked items. Defaults to `256`.                                                                                                                                          |
| **`thumbnailQuality`**    | <code>number</code>  | JPEG quality for generated thumbnails (0-1). Defaults to `0.7`.                                                                                                                                                  |
| **`pickMediaFullScreen`** | <code>boolean</code> | When `true`, presents the system picker in full screen on iPad (iOS only). Overrides the `pickMediaFullScreen` plugin configuration when set. Defaults to the plugin configuration value, or `false` when unset. |


### Type Aliases


#### PhotoLibraryAuthorizationState

<code>'authorized' | 'limited' | 'denied' | 'notDetermined'</code>


#### PhotoAssetType

<code>'image' | 'video'</code>

</docgen-api>
