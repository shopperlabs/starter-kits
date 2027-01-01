# Contributing a Starter Kit

Want to share your Shopper starter kit with the community? Add it to the registry by opening a pull request.

## Requirements

These criteria apply to a free kit. A kit you sell has its own rules, described in [Paid kits](#paid-kits).

1. **Hosted on GitHub** - Your starter kit must be in a public GitHub repository (Packagist is optional: the installer supports GitHub repos directly)
2. **Valid manifest** - Your repo must contain a `shopper-kit.yaml` at the root
3. **Clear README** - Your repo must have a README with installation instructions
4. **Shopper version constraint** - Your `shopper-kit.yaml` must specify a `shopper` version requirement

## How to submit

1. Fork this repository
2. Add your kit entry to the `kits` array in `registry.json`:

```json
{
    "name": "My Awesome Storefront",
    "slug": "my-awesome-storefront",
    "package": "your-vendor/starter-kit-name",
    "repo": "your-vendor/starter-kit-name",
    "description": "A short description of what your kit provides (max 200 chars).",
    "author": "your-vendor",
    "shopper": "^3.0",
    "tags": ["livewire", "storefront"],
    "official": false,
    "preview": null
}
```

3. Open a pull request

## Field reference

| Field | Description | Rules |
|-------|-------------|-------|
| `name` | Display name | Required, non-empty |
| `slug` | URL-safe unique identifier | Required, lowercase kebab-case |
| `package` | Composer package name or GitHub `owner/repo` | Required, `vendor/name` format |
| `repo` | GitHub repository path | Required, `owner/repo` format |
| `description` | Short description | Required, max 200 characters |
| `author` | Author or organization name | Required |
| `shopper` | Shopper version constraint | Required, semver (e.g. `^3.0`) |
| `tags` | Categorization tags | At least one, lowercase |
| `official` | Whether it's maintained by shopperlabs | Must be `false` for community kits |
| `preview` | URL to a live demo | `null` if no demo available |
| `price` | Price shown on the website, such as `$79` | Paid kits only, with `checkout` |
| `checkout` | Page where the kit is bought | Paid kits only, `https://` URL, with `price` |

## Paid kits

You can list a kit you sell. The registry shows the kit and links to your page: you take the payment, give the customer access to the code and answer their questions. Shopper takes no part in the sale.

The repository of a paid kit is private, so the website cannot read it. What the website shows lives in this registry instead, in a folder named after the `slug` of the kit:

```
kits/my-awesome-storefront/
    shopper-kit.yaml
    README.md
    CHANGELOG.md
    screenshots/
        home.webp
```

1. Add your entry to `registry.json`, with a `price` and a `checkout` link. One is refused without the other:

```json
{
    "name": "My Awesome Storefront",
    "slug": "my-awesome-storefront",
    "package": "your-vendor/starter-kit-name",
    "repo": "your-vendor/starter-kit-name",
    "description": "A short description of what your kit provides (max 200 chars).",
    "author": "your-vendor",
    "shopper": "^3.0",
    "tags": ["livewire", "storefront"],
    "official": false,
    "preview": null,
    "price": "$79",
    "checkout": "https://example.com/my-awesome-storefront"
}
```

2. Copy the `shopper-kit.yaml` of your kit to `kits/<slug>/`. Set its `url` to your sales page, and list the images under `screenshots` with a path relative to the folder, such as `screenshots/home.webp`.
3. Add a `README.md` with what the kit covers, and how the customer receives and installs it after the purchase. `shopper:kit:install` only finds public kits, so give your own steps, such as cloning the repository.
4. Add a `CHANGELOG.md`. The website shows it as the release notes.
5. Open a pull request. In its description, link the sales page and say how we can look at the code: a kit is read before it is listed.

Open a new pull request for each release, to update the `version` of the manifest, the changelog and the screenshots. The [Next.js kit](kits/nextjs-storefront) is an example to copy.

## Common tags

Use existing tags when possible:

- `livewire` - Uses Livewire components
- `inertia` - Uses Inertia.js
- `blade` - Uses Blade templates
- `vue` - Uses Vue.js
- `react` - Uses React
- `storefront` - Full storefront implementation
- `headless` - API-only scaffold
- `minimal` - Lightweight starting point

## Validation

Your PR will be automatically validated:

- JSON syntax and schema compliance
- Unique `slug` and `package` values
- For a free kit, the GitHub repository exists and contains a `shopper-kit.yaml`
- For a paid kit, `price` and `checkout` are both set, and `kits/<slug>/shopper-kit.yaml` exists

## Guidelines

- Set `official` to `false` - only kits maintained by shopperlabs are official
- Keep your description concise and descriptive
- Choose a unique, descriptive slug
- Use relevant tags to help developers find your kit
