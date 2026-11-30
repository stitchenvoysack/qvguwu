> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<br />
<p align="center">
  <img src="https://raw.githubusercontent.com/crypto-com/chain-docs/master/docs/.vuepress/public/chain_doc_nav_logo.svg" alt="Crypto.org Chain" width="400">
</p>
<br />

# Crypto.org Chain Documentation

The documentation in this repository provides specifications and implementation details for third-party developers and contributors to the main repository.

## Getting Started

### Prerequisites

You will need:

- **NPM**
- **Oracle JDK** (for generating the PDF; deployment needs this)

### Setting Up

1. Fork this repository on GitHub.
2. Clone your forked repository (not our original one) to your hard drive with `git clone https://github.com/YOURUSERNAME/chain-docs.git`
3. `cd chain-docs`
4. Initialize and start chain-docs.

```bash
npm
npm run docs:dev
```

You can now view the docs at [http://localhost:8080](http://localhost:8080).

## Adding a New Page to the Docs

1. Create a markdown file under `/docs/getting-started/`
2. Open `/docs/.vuepress/config.js`
3. Add the file name to `sidebar` and to the `ordering` under `vuepress-plugin-export` in `plugins`

``` diff
module.exports = {
  ...,

  themeConfig: {
    ...,

    sidebar: {
      '/getting-started/': [
        '',
        ...,
+        '[Add_Your_New_File_Name_Here]'
        ...
      ]
    }
  },
  ...,

  plugins: [
    ['vuepress-plugin-export',
    {
      sorter: function(a,b){
        var ordering = {
          'Home': 0,
          ...,
+         '[Add_Your_New_File_Name_Here]': [Add_The_Number_You_Want_The_Page_Be_Ordered]
          ...,
        };
        ...
      }
    }
    ]
  ]
}
```

## Generating a PDF Version of the Site

Go to ``chain-docs/docs``, then run:

```bash
vuepress export
```

PDF styling is configured in `/docs/.vuepress/config.js`; see the [Puppeteer doc](https://pptr.dev/#?product=Puppeteer&version=v2.1.0&show=api-pagepdfoptions) for the complete page API when generating a PDF.

``` diff
module.exports = {
  plugins: [
    ['vuepress-plugin-export',
    {
      page: {         // Puppeteer.page.pdf([options])
        format: 'A4',
        printBackground: true,
        margin: {
          top: 60,
          left: 20,
          right: 20,
          bottom: 60
        }
      },
      sorter: function(a,b){
        ...,
      }
    }
    ]
  ]
}
```

A PDF version of the site will be generated under the ``/docs`` path.

## Deploying Chain-doc to GitHub Pages

1. Make sure you are

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
