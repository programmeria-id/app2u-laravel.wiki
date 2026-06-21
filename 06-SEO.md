# SEO - Search Engine Optimization

This is feature to support SEO.

## File Structure
```bash
app/
  Services/Spa/
    SpaResponse.php     ← fluent response builder
  Facades/
    Spa.php             ← static entry point (no registration needed)
  Http/Controllers/Web/
    SpaController.php   ← clean controllers using Spa::render()
resources/views/
  spa.blade.php         ← updated with JSON-LD + data-page props
```

No `config/app.php` registration needed — `Spa` is not a real Laravel Facade, it's a plain static class that creates `SpaResponse` instances. Simpler and works the same way.

## How It All Works
**`Spa::render()`** returns a `SpaResponse` instance. Since `SpaResponse` implements `Responsable`, returning it from a controller works natively — Laravel calls `toResponse()` automatically.

**JSON-LD** is emitted in `<head>` as `<script type="application/ld+json">` blocks. LLM crawlers (Googlebot, GPTBot, ClaudeBot) read these without executing JavaScript.
**data-page** on the `#app` div passes server-side props to React on first load:
```typescript
// main.tsx — read props from server on boot
const appEl = document.getElementById('app');
const pageData = JSON.parse(appEl?.dataset.page ?? '{}');
const initialProps = pageData.props ?? {};
```

**Usage for dynamic pages** — pass SSR data directly to avoid an extra API call:
```php
// Example: blog post page with full SEO
public function post(Post $post){
  return Spa::render()
    ->title($post->title)
    ->description($post->excerpt)
    ->image(asset('storage/' . $post->cover))
    ->type('article')
    ->schemaArticle([
      'headline' => $post->title,
      'datePublished' => $post->created_at->toIso8601String(),
      'author' => ['@type' => 'Person', 'name' => $post->author->name]
    ])
    ->schemaBreadcrumb([
      ['name' => 'Home', 'url' => config('app.url')],
      ['name' => 'Blog', 'url' => url('/blog')],
      ['name' => $post->title, 'url' => request()->url()]
    ])
    ->props(['post' => $post]); // React reads this without API call
}
```

## Files:

**app/Services/Spa/SpaResponse.php:**
```php
<?php
namespace App\Services\Spa;
use Illuminate\Contracts\Support\Responsable;

class SpaResponse implements Responsable{
  private string $view;
  private array $meta;
  private array $props;
  private array $jsonLd;

  public function __construct(string $view = 'spa'){
    $this->view = $view;
    $this->props = [];
    $this->jsonLd = [];
    $this->meta = [
      'title' => config('app.name'),
      'description' => config('seo.default_description', 'Welcome to ' . config('app.name')),
      'image' => asset(config('seo.default_image', 'images/og-default.jpg')),
      'url' => request()->url(),
      'type' => 'website',
      'robots' => 'index,follow'
    ];
  }

  /**
   * Meta helpers
   */

  public function title(string $title, bool $withSuffix = true): static{
    $this->meta['title'] = $withSuffix
      ? $title . ' • ' . config('app.name')
      : $title;
    return $this;
  }

  public function description(string $description): static{
    $this->meta['description'] = $description;
    return $this;
  }

  public function image(string $url): static{
    $this->meta['image'] = $url;
    return $this;
  }

  public function type(string $type): static{
    $this->meta['type'] = $type;
    return $this;
  }

  public function robots(string $robots): static{
    $this->meta['robots'] = $robots;
    return $this;
  }

  /**
   * Shorthand — noindex, nofollow.
   * Use on all auth-required or private pages.
   */
  public function noIndex(): static{
    return $this->robots('noindex,nofollow');
  }

  /**
   * Set any extra meta key freely.
   */
  public function withMeta(string $key, mixed $value): static{
    $this->meta[$key] = $value;
    return $this;
  }

  /**
   * Props — passed to React via data-page attribute on #app div
   * Great for: initial auth state, feature flags, server-side config, 
   * any data that avoids an extra API call on first paint
   */
  public function props(array $props): static{
    $this->props = array_merge($this->props, $props);
    return $this;
  }

  public function prop(string $key, mixed $value): static{
    $this->props[$key] = $value;
    return $this;
  }

  /**
   * JSON-LD — structured data for SEO bots and LLM crawlers
   */
  public function jsonLd(array $schema): static{
    $this->jsonLd[] = array_merge(
      ['@context' => 'https://schema.org'],
      $schema
    );
    return $this;
  }

  /**
   * Preset schemas
   */

  public function schemaWebSite(): static{
    return $this->jsonLd([
      '@type' => 'WebSite',
      'name' => config('app.name'),
      'url' => config('app.url')
    ]);
  }

  public function schemaOrganization(): static{
    return $this->jsonLd([
      '@type' => 'Organization',
      'name' => config('app.name'),
      'url' => config('app.url'),
      'logo' => asset('images/logo.png')
    ]);
  }

  public function schemaBreadcrumb(array $items): static{
    return $this->jsonLd([
      '@type' => 'BreadcrumbList',
      'itemListElement' => array_map(
        fn($item, $i) => [
          '@type' => 'ListItem',
          'position' => $i + 1,
          'name' => $item['name'],
          'item' => $item['url'] ?? null
        ],
        $items,
        array_keys($items)
      )
    ]);
  }

  public function schemaArticle(array $data): static{
    return $this->jsonLd(array_merge([
      '@type' => 'Article',
      'publisher' => [
        '@type' => 'Organization',
        'name' => config('app.name')
      ]
    ], $data));
  }

  /**
   * Render
   */
  private function makeView(): \Illuminate\View\View{
    $this->meta['url'] = request()->url();

    return view($this->view, [
      'meta' => $this->meta,
      'page' => [
        'props' => $this->props,
        'url' => request()->fullUrl()
      ],
      'jsonLd' => $this->jsonLd
    ]);
  }

  public function toResponse($request){
    return $this->makeView()->toResponse($request);
  }
}
```

**app/Facades/Spa.php:**
```php
<?php
namespace App\Facades;
use App\Services\Spa\SpaResponse;

/**
 * @method static SpaResponse title(string $title, bool $withSuffix = true)
 * @method static SpaResponse description(string $description)
 * @method static SpaResponse image(string $url)
 * @method static SpaResponse type(string $type)
 * @method static SpaResponse robots(string $robots)
 * @method static SpaResponse noIndex()
 * @method static SpaResponse withMeta(string $key, mixed $value)
 * @method static SpaResponse props(array $props)
 * @method static SpaResponse prop(string $key, mixed $value)
 * @method static SpaResponse jsonLd(array $schema)
 * @method static SpaResponse schemaWebSite()
 * @method static SpaResponse schemaOrganization()
 * @method static SpaResponse schemaBreadcrumb(array $items)
 * @method static SpaResponse schemaArticle(array $data)
 */
class Spa{
  /**
   * Create a new SpaResponse for the public SPA shell.
   */
  public static function render(): SpaResponse{
    return new SpaResponse('spa');
  }

  /**
   * Create a new SpaResponse for the admin shell.
   */
  public static function admin(): SpaResponse{
    return new SpaResponse('admin');
  }

  /**
   * Create a new SpaResponse for a custom view.
   */
  public static function view(string $view): SpaResponse{
    return new SpaResponse($view);
  }
}
```

**app/Http/Controllers/Web/SpaController.php:**
```php
<?php
namespace App\Http\Controllers\Web;
use App\Facades\Spa;
use App\Http\Controllers\Controller;
use Dedoc\Scramble\Attributes\ExcludeAllRoutesFromDocs;

#[ExcludeAllRoutesFromDocs]
class SpaController extends Controller{
  /**
   * Catch-all fallback — React 404 handles unknown routes.
   */
  public function index(){
    return Spa::render();
  }

  /**
   * Home page — includes WebSite + Organization schema
   */
  public function home(){
    return Spa::render()
      ->title(config('app.name'), false)
      ->description('Welcome to ' . config('app.name') . '. Your platform description here.')
      ->schemaWebSite()
      ->schemaOrganization();
  }

  /**
   * About page.
   */
  public function about(){
    return Spa::render()
      ->title('About Us')
      ->description('Learn more about who we are and what we do.')
      ->schemaBreadcrumb([
        ['name' => 'Home', 'url' => config('app.url')],
        ['name' => 'About Us', 'url' => request()->url()]
      ]);
  }

  /**
   * Contact page.
   */
  public function contact(){
    return Spa::render()
      ->title('Contact Us')
      ->description('Get in touch with our team.')
      ->schemaBreadcrumb([
        ['name' => 'Home', 'url' => config('app.url')],
        ['name' => 'Contact', 'url' => request()->url()]
      ]);
  }

  /**
   * Login page — noindex (guest only).
   */
  public function login(){
    return Spa::render()
      ->title('Sign In')
      ->description('Sign in to your account.')
      ->noIndex();
  }

  /**
   * Register page — noindex (guest only).
   */
  public function register(){
    return Spa::render()
      ->title('Create Account')
      ->description('Create a new account and get started.')
      ->noIndex();
  }

  /**
   * Forgot password page — noindex (guest only).
   */
  public function forgotPassword(){
    return Spa::render()
      ->title('Forgot Password')
      ->description('Reset your account password.')
      ->noIndex();
  }

  /**
   * Settings page — noindex (auth only).
   */
  public function settings(){
    return Spa::render()
      ->title('Settings')
      ->description('Manage your account settings.')
      ->noIndex();
  }

  /**
   * Admin dashboard — separate shell view, noindex.
   */
  public function dashboard(){
    return Spa::admin()
      ->title('Dashboard')
      ->description('Admin dashboard.')
      ->noIndex();
  }
}
```

**resources/views/spa.blade.php:**
```php
@php
  $appName = config('app.name');
  $lang = str_replace('_', '-', app()->getLocale());
  $baseUrl = url('');
@endphp
<!DOCTYPE html>
<html lang="{{ $lang }}" translate="no" class="notranslate">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#1677ff">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="format-detection" content="telephone=no,address=no,email=no">
  {{-- Robots --}}
  <meta name="robots" content="{{ $meta['robots'] }}">

  {{-- Primary SEO --}}
  <title>{{ $meta['title'] }}</title>
  <meta name="description" content="{{ $meta['description'] }}">
  <link rel="canonical" href="{{ $meta['url'] }}">

  {{-- Open Graph --}}
  <meta property="og:type" content="{{ $meta['type'] }}">
  <meta property="og:url" content="{{ $meta['url'] }}">
  <meta property="og:title" content="{{ $meta['title'] }}">
  <meta property="og:description" content="{{ $meta['description'] }}">
  <meta property="og:image" content="{{ $meta['image'] }}">
  <meta property="og:site_name" content="{{ $appName }}">

  {{-- Twitter Card --}}
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:url" content="{{ $meta['url'] }}">
  <meta name="twitter:title" content="{{ $meta['title'] }}">
  <meta name="twitter:description" content="{{ $meta['description'] }}">
  <meta name="twitter:image" content="{{ $meta['image'] }}">

  {{-- CSRF for Sanctum SPA --}}
  <meta name="csrf-token" content="{{ csrf_token() }}">

  {{-- JSON-LD Structured Data — for SEO bots and LLM crawlers --}}
  @if(!empty($jsonLd))
    @foreach($jsonLd as $schema)
      <script type="application/ld+json">{!! json_encode($schema, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT) !!}</script>
    @endforeach
  @endif

  {{-- Favicon --}}
  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="apple-touch-icon" href="/logo-180x180.png">

  {{-- App config exposed to JS --}}
  <script>
    const APP = Object.freeze({
      name: "{{ $appName }}",
      api: "{{ $baseUrl }}/api/v1",
      timeout: {{ config('app.timeout', 30000) }},
      defaultLang: "{{ config('app.locale') }}",
      locales: {
        id: "Indonesia",
        en: "English"
      }
    });
  </script>

  @viteReactRefresh
  @vite(['resources/css/app.scss', 'resources/ts/main.tsx'])
</head>
<body class="antialiased min-h-screen bg-main">

  {{-- Initial loading indicator --}}
  <div id="loaderApp" data-nosnippet="true">
    <img src="/logo-32x32.png" alt="" draggable="false">
    <b class="spin-border" style="width:4rem;height:4rem" role="status" aria-label="Loading"></b>
  </div>

  {{--
    React mounts here.
    data-page passes server-side props to React on first load —
    avoids extra API call for data available at render time.
    LLM crawlers and SSR tools can read this JSON directly.
  --}}
  <div
    id="app"
    data-page="{{ json_encode($page, JSON_HEX_TAG | JSON_HEX_APOS | JSON_HEX_QUOT | JSON_HEX_AMP | JSON_UNESCAPED_UNICODE) }}"
  ></div>

  {{-- No JavaScript fallback --}}
  <noscript>
    <style>#loaderApp { display: none } .nojs { font-family: Arial; font-size: 1rem }</style>
    <div class="nojs" data-nosnippet="true">
      <b style="font-size:3rem">⚠️</b>
      <p>{{ __('nojs') }}.</p>
      <a rel="noopener noreferrer" target="_blank" href="https://www.enablejavascript.io/{{ $lang }}">
        {{ __('guide') }}
      </a>
    </div>
  </noscript>
</body>
</html>
```

## eep
1. SpaResponse / Spa::render() pattern
2. JSON-LD support inside Blade
3. Server-provided page props for first load hydration
4. Responsable return type
5. Separate Spa::render() and Spa::admin()
6. SEO metadata generated in Laravel, not in React

## Change
1. Use window.__APP__ instead of data-page
2. Split “page payload” from “global app payload”
3. Make hydration compatible with Refine useOne, useList, useTable
4. Add a small payload contract (kind, resource, key, data)
5. Do not rely on raw props only
6. Add support for product/article/page specific schema helpers
7. Be careful passing large JSON into HTML attributes like data-page
8. For admin pages, don’t hydrate table/list data unless you really need it

### The biggest change recommend: use `window.__APP__`, not `data-page`

Current Blade uses:
```blade
<div
  id="app"
  data-page="{{ json_encode($page, ...) }}"
></div>
```

This works, but I would not use it as the main transport for app hydration.

### Why I prefer `window.__APP__`

1. Safer for larger payloads

For product detail, article detail, category page, etc., payload can get bigger:

- product images
- variants
- category info
- breadcrumbs
- related products
- auth user
- feature flags

Putting all of that into a single HTML attribute is awkward.

2. Easier to structure

With `window.__APP__` you can do:
```html
<script>
window.__APP__ = {
  locale: "id",
  user: {...},
  page: {
    kind: "one",
    resource: "products",
    key: "premium-abaya",
    data: {...}
  }
};
</script>
```

That’s much cleaner than serializing nested JSON into `data-page`.

3. Better for Refine hydration

If you want to hydrate `useOne`, `useList`, `useTable`, a top-level JS object is easier to inspect and consume.

### What I would change in your architecture

#### 1) Change page transport from `data-page` to `window.__APP__`
In Blade

Instead of:
```blade
<div id="app" data-page="..."></div>
```

I recommend:
```blade
<script>
  window.__APP__ = {!! json_encode(
    $app,
    JSON_UNESCAPED_UNICODE |
    JSON_UNESCAPED_SLASHES |
    JSON_HEX_TAG |
    JSON_HEX_APOS |
    JSON_HEX_QUOT |
    JSON_HEX_AMP
  ) !!};
</script>

<div id="app"></div>
```

#### 2) Separate global app data from page hydration data

Right now your page is:

```php
[
  'props' => $this->props,
  'url' => request()->fullUrl()
]
```

I’d make the payload more explicit.

##### Recommended shape

```php
[
  'locale' => app()->getLocale(),
  'user' => auth()->user(),
  'page' => [
    'kind' => 'one', // one | list | table | custom
    'resource' => 'products',
    'key' => $product->slug,
    'props' => [
      'product' => $product,
    ],
    'meta' => [
      'url' => request()->fullUrl(),
    ],
  ],
]
```

This makes hydration predictable.

#### 3) Don’t use generic `props()` alone for everything

Your current API:

```php
->props(['post' => $post])
```

works, but for Refine hydration it’s not enough by itself.

Refine/TanStack needs to know what kind of query this payload belongs to.

For example:

- is it a `useOne("products", slug)` payload?
- is it a `useList("products")` payload?
- is it a `useTable("users")` payload?
- is it just custom page props?

So I would extend `SpaResponse` with page helpers.

#### 4) Add explicit hydration helpers to `SpaResponse`

I recommend adding these methods:

- `pageOne(string $resource, mixed $key, array|Model $data, array $props = [])`
- `pageList(string $resource, iterable $data, array $props = [])`
- `pageTable(string $resource, iterable $data, int $total, array $props = [])`
- `pageCustom(array $props = [])`

This lets the backend describe what React should hydrate.

##### Example implementation

`SpaResponse.php`

Below is the shape I’d use conceptually.

```php
<?php
namespace App\Services\Spa;

use Illuminate\Contracts\Support\Responsable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Http\Response;
use Illuminate\View\View;

class SpaResponse implements Responsable{
  private string $view;
  private array $meta = [];
  private array $jsonLd = [];
  private array $app = [];

  public function __construct(string $view = 'spa'){
    $this->view = $view;

    $this->meta = [
      'title' => config('app.name'),
      'description' => config('seo.default_description', 'Welcome to ' . config('app.name')),
      'image' => asset(config('seo.default_image', 'images/og-default.jpg')),
      'url' => request()->url(),
      'type' => 'website',
      'robots' => 'index,follow',
    ];

    $this->app = [
      'locale' => app()->getLocale(),
      'user' => auth()->user(),
      'page' => null,
    ];
  }

  public function title(string $title, bool $withSuffix = true): static{
    $this->meta['title'] = $withSuffix
      ? $title . ' • ' . config('app.name')
      : $title;

    return $this;
  }

  public function description(string $description): static{
    $this->meta['description'] = $description;
    return $this;
  }

  public function image(string $url): static{
    $this->meta['image'] = $url;
    return $this;
  }

  public function type(string $type): static{
    $this->meta['type'] = $type;
    return $this;
  }

  public function robots(string $robots): static{
    $this->meta['robots'] = $robots;
    return $this;
  }

  public function noIndex(): static{
    return $this->robots('noindex,nofollow');
  }

  public function withMeta(string $key, mixed $value): static{
    $this->meta[$key] = $value;
    return $this;
  }

  public function withUser(mixed $user): static{
    $this->app['user'] = $user;
    return $this;
  }

  public function withLocale(?string $locale = null): static{
    $this->app['locale'] = $locale ?? app()->getLocale();
    return $this;
  }

  /**
   * Generic page payload.
   */
  public function page(array $page): static{
    $this->app['page'] = array_merge([
      'kind' => 'custom',
      'resource' => null,
      'key' => null,
      'props' => [],
      'meta' => [
        'url' => request()->fullUrl(),
      ],
    ], $page);

    return $this;
  }

  /**
   * Hydrate Refine useOne / detail page.
   */
  public function pageOne(
    string $resource,
    mixed $key,
    mixed $data,
    array $props = []
  ): static {
    return $this->page([
      'kind' => 'one',
      'resource' => $resource,
      'key' => $key,
      'data' => $data,
      'props' => $props,
    ]);
  }

  /**
   * Hydrate Refine useList.
   */
  public function pageList(
    string $resource,
    iterable $data,
    array $props = []
  ): static {
    return $this->page([
      'kind' => 'list',
      'resource' => $resource,
      'data' => $data,
      'props' => $props,
    ]);
  }

  /**
   * Hydrate Refine useTable.
   */
  public function pageTable(
    string $resource,
    iterable $data,
    int $total,
    array $props = []
  ): static {
    return $this->page([
      'kind' => 'table',
      'resource' => $resource,
      'data' => $data,
      'total' => $total,
      'props' => $props,
    ]);
  }

  public function prop(string $key, mixed $value): static{
    $page = $this->app['page'] ?? [
      'kind' => 'custom',
      'resource' => null,
      'key' => null,
      'props' => [],
      'meta' => [
        'url' => request()->fullUrl(),
      ],
    ];

    $page['props'][$key] = $value;
    $this->app['page'] = $page;

    return $this;
  }

  public function jsonLd(array $schema): static{
    $this->jsonLd[] = array_merge(
      ['@context' => 'https://schema.org'],
      $schema
    );

    return $this;
  }

  public function schemaWebSite(): static{
    return $this->jsonLd([
      '@type' => 'WebSite',
      'name' => config('app.name'),
      'url' => config('app.url'),
    ]);
  }

  public function schemaOrganization(): static{
    return $this->jsonLd([
      '@type' => 'Organization',
      'name' => config('app.name'),
      'url' => config('app.url'),
      'logo' => asset('images/logo.png'),
    ]);
  }

  public function schemaBreadcrumb(array $items): static{
    return $this->jsonLd([
      '@type' => 'BreadcrumbList',
      'itemListElement' => array_map(
        fn ($item, $i) => [
          '@type' => 'ListItem',
          'position' => $i + 1,
          'name' => $item['name'],
          'item' => $item['url'] ?? null,
        ],
        $items,
        array_keys($items)
      ),
    ]);
  }

  public function schemaArticle(array $data): static{
    return $this->jsonLd(array_merge([
      '@type' => 'Article',
      'publisher' => [
        '@type' => 'Organization',
        'name' => config('app.name'),
      ],
    ], $data));
  }

  public function schemaProduct(array $data): static{
    return $this->jsonLd(array_merge([
      '@type' => 'Product',
    ], $data));
  }

  protected function makeView(): View{
    $this->meta['url'] = request()->url();

    return view($this->view, [
      'meta' => $this->meta,
      'app' => $this->app,
      'jsonLd' => $this->jsonLd,
  ]);
  }

  public function toResponse($request): Response|\Illuminate\Http\Response{
    return $this->makeView()->toResponse($request);
  }
}
```

#### 5) Update the Blade to use `window.__APP__`
`resources/views/spa.blade.php`

Replace your `data-page` transport with this:

```blade
@php
  $appName = config('app.name');
  $lang = str_replace('_', '-', app()->getLocale());
  $baseUrl = url('');
@endphp
<!DOCTYPE html>
<html lang="{{ $lang }}" translate="no" class="notranslate">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#1677ff">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="format-detection" content="telephone=no,address=no,email=no">

  <meta name="robots" content="{{ $meta['robots'] }}">

  <title>{{ $meta['title'] }}</title>
  <meta name="description" content="{{ $meta['description'] }}">
  <link rel="canonical" href="{{ $meta['url'] }}">

  <meta property="og:type" content="{{ $meta['type'] }}">
  <meta property="og:url" content="{{ $meta['url'] }}">
  <meta property="og:title" content="{{ $meta['title'] }}">
  <meta property="og:description" content="{{ $meta['description'] }}">
  <meta property="og:image" content="{{ $meta['image'] }}">
  <meta property="og:site_name" content="{{ $appName }}">

  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:url" content="{{ $meta['url'] }}">
  <meta name="twitter:title" content="{{ $meta['title'] }}">
  <meta name="twitter:description" content="{{ $meta['description'] }}">
  <meta name="twitter:image" content="{{ $meta['image'] }}">

  <meta name="csrf-token" content="{{ csrf_token() }}">

  @if(!empty($jsonLd))
    @foreach($jsonLd as $schema)
      <script type="application/ld+json">
{!! json_encode($schema, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE) !!}
      </script>
    @endforeach
  @endif

  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="apple-touch-icon" href="/logo-180x180.png">

  <script>
    const APP = Object.freeze({
      name: "{{ $appName }}",
      api: "{{ $baseUrl }}/api/v1",
      timeout: {{ config('app.timeout', 30000) }},
      defaultLang: "{{ config('app.locale') }}",
      locales: {
        id: "Indonesia",
        en: "English"
      }
    });

    window.__APP__ = {!! json_encode(
      $app,
      JSON_UNESCAPED_UNICODE |
      JSON_UNESCAPED_SLASHES |
      JSON_HEX_TAG |
      JSON_HEX_APOS |
      JSON_HEX_QUOT |
      JSON_HEX_AMP
    ) !!};
  </script>

  @viteReactRefresh
  @vite(['resources/css/app.scss', 'resources/ts/main.tsx'])
</head>
<body class="antialiased min-h-screen bg-main">
  <div id="loaderApp" data-nosnippet="true">
    <img src="/logo-32x32.png" alt="" draggable="false">
    <b class="spin-border" style="width:4rem;height:4rem" role="status" aria-label="Loading"></b>
  </div>

  <div id="app"></div>

  <noscript>
    <style>#loaderApp { display: none } .nojs { font-family: Arial; font-size: 1rem }</style>
    <div class="nojs" data-nosnippet="true">
      <b style="font-size:3rem">⚠️</b>
      <p>{{ __('nojs') }}.</p>
      <a rel="noopener noreferrer" target="_blank" href="https://www.enablejavascript.io/{{ $lang }}">
        {{ __('guide') }}
      </a>
    </div>
  </noscript>
</body>
</html>
```

#### 6) Add a TS type for `window.__APP__`

`src/types/window.d.ts`

```typescript
export {};

type AppPageKind = "one" | "list" | "table" | "custom";

interface AppPagePayload<T = any> {
  kind: AppPageKind;
  resource?: string | null;
  key?: string | number | null;
  data?: T;
  total?: number;
  props?: Record<string, any>;
  meta?: Record<string, any>;
}

interface AppPayload {
  locale?: string;
  user?: any;
  page?: AppPagePayload | null;
}

declare global {
  interface Window {
    __APP__?: AppPayload;
  }
}
```

#### 7) Create a hydration helper layer for Refine

This is the important part.

You said you want to leverage Refine hooks like `useOne`, `useList`, `useTable`. I agree.
I would not read `window.__APP__` directly inside every page component.

Instead, create a small hydration helper.

`src/utils/spaHydration.ts`

```typescript
type PagePayload = NonNullable<Window["__APP__"]>["page"];

const getPage = (): PagePayload | null => {
  return window.__APP__?.page ?? null;
};

const clearPage = () => {
  if (window.__APP__) {
    window.__APP__.page = null;
  }
};

export const consumeOne = (
  resource: string,
  key?: string | number,
) => {
  const page = getPage();

  if (!page || page.kind !== "one") {
    return undefined;
  }

  if (page.resource !== resource) {
    return undefined;
  }

  if (
    key !== undefined &&
    page.key !== undefined &&
    String(page.key) !== String(key)
  ) {
    return undefined;
  }

  const initialData = {
    data: page.data,
  };

  clearPage();

  return initialData;
};

export const consumeList = (resource: string) => {
  const page = getPage();

  if (!page || page.kind !== "list") {
    return undefined;
  }

  if (page.resource !== resource) {
    return undefined;
  }

  const initialData = {
    data: page.data ?? [],
  };

  clearPage();

  return initialData;
};

export const consumeTable = (resource: string) => {
  const page = getPage();

  if (!page || page.kind !== "table") {
    return undefined;
  }

  if (page.resource !== resource) {
    return undefined;
  }

  const initialData = {
    data: page.data ?? [],
    total: page.total ?? 0,
  };

  clearPage();

  return initialData;
};

export const getPageProps = <T = Record<string, any>>() => {
  return (window.__APP__?.page?.props ?? {}) as T;
};
```

#### 8) Wrap Refine hooks

`src/hooks/useHydratedOne.ts`

```typescript
import { useOne, UseOneProps } from "@refinedev/core";
import { consumeOne } from "@/utils/spaHydration";

export const useHydratedOne = <
  TData = any,
  TError = any
>(
  props: UseOneProps<TData, TError>
) => {
  const initialData = consumeOne(
    props.resource,
    props.id
  );

  return useOne({
    ...props,
    queryOptions: {
      ...props.queryOptions,
      initialData,
      enabled: initialData ? false : props.queryOptions?.enabled,
    },
  });
};
```

`src/hooks/useHydratedList.ts`

```typescript
import { useList, UseListProps } from "@refinedev/core";
import { consumeList } from "@/utils/spaHydration";

export const useHydratedList = <
  TData = any,
  TError = any
>(
  props: UseListProps<TData, TError>
) => {
  const initialData = consumeList(props.resource);

  return useList({
    ...props,
    queryOptions: {
      ...props.queryOptions,
      initialData,
      enabled: initialData ? false : props.queryOptions?.enabled,
    },
  });
};
```

`src/hooks/useHydratedTable.ts`

For `useTable`, the returned structure needs to match what Refine expects for the underlying list query.

```typescript
import { useTable, UseTableProps } from "@refinedev/core";
import { consumeTable } from "@/utils/spaHydration";

export const useHydratedTable = <
  TData = any,
  TError = any
>(
  props: UseTableProps<TData, TError> = {}
) => {
  const resource = props.resource ?? "";
  const initialData = resource
    ? consumeTable(resource)
    : undefined;

  return useTable({
    ...props,
    queryOptions: {
      ...props.queryOptions,
      initialData,
      enabled: initialData ? false : props.queryOptions?.enabled,
    },
  });
};
```

#### 9) Example: product detail page

**Laravel controller**

```php
use App\Facades\Spa;
use App\Models\Product;

public function showProduct(Product $product){
  return Spa::render()
    ->title($product->name)
    ->description($product->excerpt ?: $product->name)
    ->image(asset('storage/' . $product->cover))
    ->type('product')
    ->schemaBreadcrumb([
      ['name' => 'Home', 'url' => config('app.url')],
      ['name' => 'Products', 'url' => url('/products')],
      ['name' => $product->name, 'url' => request()->url()],
    ])
    ->schemaProduct([
      'name' => $product->name,
      'description' => $product->excerpt ?: $product->name,
      'image' => [asset('storage/' . $product->cover)],
      'sku' => $product->sku,
      'offers' => [
        '@type' => 'Offer',
        'priceCurrency' => 'IDR',
        'price' => $product->price,
        'availability' => $product->stock > 0
          ? 'https://schema.org/InStock'
          : 'https://schema.org/OutOfStock',
        'url' => request()->url(),
      ],
    ])
    ->pageOne(
      'products',
      $product->slug,
      $product,
      [
        'breadcrumb' => [
          ['name' => 'Home', 'url' => '/'],
          ['name' => 'Products', 'url' => '/products'],
          ['name' => $product->name, 'url' => request()->path()],
        ],
      ]
    );
}
```

**React page**

```typescript
import { useParams } from "react-router";
import { useHydratedOne } from "@/hooks/useHydratedOne";
import { getPageProps } from "@/utils/spaHydration";

export default function ProductPage() {
  const { slug } = useParams();
  const pageProps = getPageProps<{ breadcrumb?: any[] }>();

  const { result, query } = useHydratedOne({
    resource: "products",
    id: slug,
  });

  const product = result?.data;

  if (query.isLoading) {
    return <div>Loading...</div>;
  }

  return (
    <div>
      <h1>{product?.name}</h1>
      <pre>{JSON.stringify(pageProps.breadcrumb, null, 2)}</pre>
    </div>
  );
}
```

On first full page load:

- Laravel queries product once
- SEO tags rendered
- `window.__APP__.page` contains product data
- `useHydratedOne()` consumes it
- No duplicate `/api/products/...` call

On client-side navigation later, the hook falls back to normal Refine fetching.

#### 10) Example: home page list hydration

**Laravel**

```php
public function home(){
  $featured = Product::query()
    ->latest()
    ->limit(12)
    ->get();

  return Spa::render()
    ->title(config('app.name'), false)
    ->description('Welcome to ' . config('app.name'))
    ->schemaWebSite()
    ->schemaOrganization()
    ->pageList('featured-products', $featured, [
      'sectionTitle' => 'Featured Products',
    ]);
}
```

**React**

```typescript
import { useHydratedList } from "@/hooks/useHydratedList";
import { getPageProps } from "@/utils/spaHydration";

export default function HomePage() {
  const props = getPageProps<{ sectionTitle?: string }>();

  const { result } = useHydratedList({
    resource: "featured-products",
  });

  const products = result?.data ?? [];

  return (
    <section>
      <h2>{props.sectionTitle}</h2>
      {products.map((item: any) => (
        <div key={item.id}>{item.name}</div>
      ))}
    </section>
  );
}
```

#### 11) For admin pages: be selective with hydration

I would not hydrate admin `useTable()` by default unless the first page truly benefits from it.

Example:

- `/app/settings/users`
- `/app/orders`
- `/app/products`

These are authenticated, non-indexed admin pages. SEO doesn’t matter there.

So I’d keep admin pages simpler:

use normal Refine fetching
optionally hydrate only auth user / locale / permissions
maybe hydrate dashboard summary cards if you render them in Blade

So for admin shell, I’d usually use `window.__APP__` mainly for:

```php
[
  'locale' => app()->getLocale(),
  'user' => auth()->user(),
  'page' => [
    'kind' => 'custom',
    'props' => [
      'abilities' => [...],
      'menu' => [...],
    ],
  ],
]
```

Not for full user tables.

#### 12) I would add `schemaProduct()` and maybe `schemaFAQ()`

Your current builder has:

- `schemaWebSite()`
- `schemaOrganization()`
- `schemaBreadcrumb()`
- `schemaArticle()`

For your Muslim fashion ecommerce, I’d definitely add:

- `schemaProduct(array $data)`
- maybe `schemaFAQ(array $items)` later
- maybe `schemaCollectionPage()` or just generic `jsonLd()`

#### 13) I would keep `Spa` as a plain static class exactly like you proposed

This part is good.
No need to register a true Laravel facade just for this.

#### 14) Small Blade improvement: add `@stack('head')` if you want future flexibility

Optional, but useful.

```blade
@stack('head')
```

That gives you an easy escape hatch later if some page needs extra tags.

#### 15) Security / payload recommendation

Be careful with what you put into `window.__APP__`.

For example, don’t dump a full model if it contains fields you don’t want on the client.

For public product pages, I’d strongly consider using a dedicated resource / transformer:

```php
->pageOne(
  'products',
  $product->slug,
  ProductResource::make($product)->resolve()
)
```

instead of raw Eloquent model.

Same for auth user if needed.

### My final recommendation for your implementation

**I would ship it with this structure**

**Backend**
- `app/Services/Spa/SpaResponse.php`
- `app/Facades/Spa.php`
- `SpaController`
- dedicated public page controllers for product/article/category if needed

**Blade**
- render SEO meta
- render JSON-LD
- expose `APP`
- expose `window.__APP__`

**React**
- `src/types/window.d.ts`
- `src/utils/spaHydration.ts`
- `src/hooks/useHydratedOne.ts`
- `src/hooks/useHydratedList.ts`
- `src/hooks/useHydratedTable.ts`

### My opinion on your current markdown design

**What’s already strong**

- the backend API is clean
- `Responsable` is the right choice
- schema helpers are a good idea
- controller usage is nice and readable
- separate admin shell is good
- the concept of first-load props is correct

**What I would change before implementing**

- replace `data-page` with `window.__APP__`
- make page payload structured for Refine hydration
- add page hydration helpers (`pageOne`, `pageList`, `pageTable`)
- keep JSON-LD only for SEO, not app hydration
- don’t over-hydrate admin tables unless needed

