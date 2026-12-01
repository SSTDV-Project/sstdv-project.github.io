# SSTDV : Synthetic Spatio-Temporal Data Vault

**SSTDV (Synthetic Spatio-Temporal Data Vault)** is a research project for generating and evaluating synthetic data from real-world spatio-temporal data.

🌐 **Website:** [https://sstdv-project.github.io](https://sstdv-project.github.io)\
💻 **GitHub:** [github.com/SSTDV-Project](https://github.com/SSTDV-Project/)

![SSTDV Main Figure](./src/assets/images/SSTDV_main_figure.png)

<details open>
<summary>Table of Contents</summary>

- [About](#about)
  - [Research Goals](#research-goals)
  - [Research Areas](#research-areas)
  - [Research Team](#research-team)
  - [Research Outcomes](#research-outcomes)
- [Website Contents](#website-contents)
- [Open-Source Software](#open-source-software)
- [Development](#development)
  - [Project Structure](#project-structure)
  - [Commands](#commands)
  - [Deployment](#deployment)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)
- [License](#license)

</details>

## About

### Research Goals

Developing high-quality synthetic spatio-temporal data generation and evaluation technologies through domain knowledge-aware source data enhancement, applied and validated in medical imaging and environmental domains.

| Goal                         | Description                                                                                                                                                         |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Data Quality Enhancement** | Correct inherent errors in source data, resolve inter-modal inconsistencies, and generate continuous high-resolution spatio-temporal data.                          |
| **Data Augmentation**        | Address data imbalance and bias, including anomalies, lesions, and extreme events, through knowledge-based structure and dynamics modeling of spatio-temporal data. |
| **Data Inference**           | Generate data that is difficult to collect in the real world or not collected across time, space, or individuals through multivariate correlation modeling.         |

### Research Areas

Research directions for synthetic data generation, quality evaluation, and validation.

#### 1. Synthetic Data Generation

- 🧠 **Knowledge Encoding** : Encode domain prior knowledge, including structures, dynamics, and physical constraints, into computable representations and generative models.
- 🎯 **Objective-Reinforced** : Train generative models guided by domain-specific objectives and reward functions.
- 🌊 **Data Assimilation** : Improve spatio-temporal synthesis accuracy by correcting accumulated errors and data gaps through data perturbation techniques.
- 🔗 **Relationship Modeling** : Model correlations, causality, and teleconnections among multivariate spatio-temporal variables for learning- and inference-based generation.

#### 2. Quality Evaluation

- 📊 **Statistical Similarity** : Evaluate distributional similarity and inter-variable correlations between synthetic and real data.
- ✅ **Objective Relevance** : Assess the contribution of synthetic data to downstream AI model performance using fixed models and domain-specific evaluation metrics.
- 🧑‍⚕️ **Expert Turing Test** : Develop domain-expert evaluation protocols to validate the realism and utility of synthetic spatio-temporal data.

#### 3. Validation & Commercialization

- 🩺 **Use Cases** : Validate synthetic data through applications in brain aging, neurodegenerative disease prediction, and breast cancer post-surgical outcome prediction.
- 🌐 **Open Release & Services** : Release synthetic datasets and software, and provide cloud-based digital services for open access and subscription-based commercialization.

### Research Team

A collaborative team of academic, public research, and industry partners working on synthetic spatio-temporal data generation, evaluation, and validation.

| Institution            | Roles                                                                                                                                                          |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **KAIST**              | <ul><li>Brain MRI-based shape extraction and conditional image generation</li><li>Evaluation using classification, detection, and prediction metrics</li></ul> |
| **Dongguk University** | <ul><li>Multivariate distribution similarity evaluation</li><li>Evaluation of longitudinal brain MRI synthesis</li></ul>                                       |
| **Beamworks**          | <ul><li>Post-surgical breast MRI generation for medical twin-based surgical planning</li></ul>                                                                 |
| **KIOST**              | <ul><li>Spatiotemporal dependency learning</li><li>Sea surface temperature forecasting</li></ul>                                                               |

### Research Outcomes

| Open-source Software | Open Datasets | Use Cases |
| :------------------: | :-----------: | :-------: |
|          14          |       7       |     2     |

## Website Contents

<table>
  <thead>
    <tr>
      <th align="left">Page</th>
      <th align="left">Section</th>
      <th align="left">Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2"><b>Home</b></td>
      <td>Project overview, research goals and areas, research team, resources, outcomes, contact</td>
    </tr>
    <tr>
      <td rowspan="3"><b>Research</b></td>
    </tr>
    <tr>
      <td>Generation</td>
      <td>Knowledge Encoding, Objective-Reinforced, Data Assimilation, Relationship Modeling</td>
    </tr>
    <tr>
      <td>Evaluation</td>
      <td>Statistical Similarity (univariate, multivariate, LMM-based longitudinal), Objective Relevance, Expert Turing Test</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Use Cases</b></td>
      <td>Virtual Brain</td>
      <td>Longitudinal brain MRI and MMSE score synthesis for neurodegenerative disease</td>
    </tr>
    <tr>
      <td>Breast Cancer Surgical Simulation</td>
      <td>Post-operative breast MRI prediction from pre-operative MRI and surgical plan</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Publications &amp; Patents</b></td>
      <td>Publications</td>
      <td>Research publications</td>
    </tr>
    <tr>
      <td>Patents</td>
      <td>Patents</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Software</b></td>
    </tr>
    <tr>
      <td>Software</td>
      <td>Open-source software repositories</td>
    </tr>
  </tbody>
</table>

## Open-Source Software

**Generation**

| Area                  | Repository                                                                      | Description                                                                                |
| :-------------------- | :------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------- |
| Knowledge Encoding    | [BrainShapeToolKit](https://github.com/SSTDV-Project/BrainShapeToolKit)         | Brain MRI-based shape extraction                                                           |
| Knowledge Encoding    | [DiffAM](https://github.com/SSTDV-Project/DiffAM)                               | Spine CT-based anatomical modeling                                                         |
| Knowledge Encoding    | [VCM](https://github.com/SSTDV-Project/VCM)                                     | Conditional brain MRI image generation                                                     |
| Knowledge Encoding    | [HF-GAN](https://github.com/SSTDV-Project/HF-GAN)                               | High-fidelity unified brain MRI synthesis                                                  |
| Objective-Reinforced  | [DiffuAug](https://github.com/SSTDV-Project/DiffuAug)                           | Breast MRI generation using Classifier-Free Diffusion Guidance with DDPM and DDIM sampling |
| Data Assimilation     | [KIOST-3D-VAR-DA](https://github.com/SSTDV-Project/KIOST-3D-VAR-DA)             | 3D-Var data assimilation with deep learning for spatiotemporal ocean data generation       |
| Relationship Modeling | [KIOST-SST-EVL](https://github.com/SSTDV-Project/KIOST-SST-EVL)                 | EVL-based SST forecasting for temporal extreme event modeling                              |
| Relationship Modeling | [KIOST-SST-Downscaling](https://github.com/SSTDV-Project/KIOST-SST-Downscaling) | GAN-based SST downscaling for spatial relation modeling                                    |

**Evaluation**

| Area                   | Repository                                                    | Description                                                                               |
| :--------------------- | :------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| Statistical Similarity | [EvalDistSim](https://github.com/SSTDV-Project/EvalDistSim)   | 1D data distribution similarity via KS test, KL divergence, and Jensen-Shannon divergence |
| Statistical Similarity | [EvalCorrSyn](https://github.com/SSTDV-Project/EvalCorrSyn)   | Evaluation of multivariate distribution similarity in synthetic data                      |
| Statistical Similarity | [EvalSynLongD](https://github.com/SSTDV-Project/EvalSynLongD) | Statistical similarity of real and synthetic longitudinal data                            |

<!-- ## Development

### Project Structure

```
/
├── .github/workflows/
│   └── actions.yaml            # GitHub Pages deployment
├── public/
│   └── images/                 # Images used in pages (logos, figures)
├── src/
│   ├── assets/
│   │   ├── favicons/
│   │   ├── images/
│   │   └── styles/
│   ├── components/
│   │   ├── common/
│   │   ├── ui/
│   │   └── widgets/            # Hero, Features, Stats, Header, Footer, ...
│   ├── config/
│   │   └── externalLinks.ts    # External links (GitHub, etc.)
│   ├── i18n/
│   │   ├── en.json             # English UI text and page contents
│   │   ├── ko.json
│   │   └── index.ts            # Supported locales and t() helper
│   ├── layouts/
│   ├── pages/
│   │   ├── index.astro         # Redirects to /{lang}/
│   │   ├── 404.astro
│   │   └── [lang]/
│   │       ├── index.astro     # Home
│   │       ├── research/       # Research overview, generation, evaluation
│   │       ├── use-cases/
│   │       ├── publications/
│   │       └── software/       # Software list + detail pages
│   ├── config.yaml             # Site settings and SEO metadata
│   └── navigation.ts           # Header / footer links
├── astro.config.ts
└── package.json
```

- Most page text lives in `src/i18n/en.json`; the home, publications, and software pages define their content directly in the `.astro` files.
- To add a publication or patent, edit the `publications` / `patents` arrays in `src/pages/[lang]/publications/index.astro`.
- To add a software repository, add a table row in `src/pages/[lang]/software/index.astro`. -->

<!-- ### Commands

All commands are run from the root of the project:

| Command           | Action                                                 |
| :---------------- | :----------------------------------------------------- |
| `npm install`     | Install dependencies                                   |
| `npm run dev`     | Start local dev server at `localhost:4000`             |
| `npm run build`   | Build the production site to `./dist/`                 |
| `npm run preview` | Preview the build locally before deploying             |
| `npm run check`   | Check the project for errors (Astro, ESLint, Prettier) |
| `npm run fix`     | Run ESLint and format code with Prettier               | -->

<!-- ### Deployment

The site is deployed to **GitHub Pages** automatically by GitHub Actions ([`.github/workflows/actions.yaml`](./.github/workflows/actions.yaml)) on every push to the `main` branch. The workflow builds the site with `npm run build` and publishes the `./dist` folder. -->

## Contact

- **Email:** [jinahpark@kaist.ac.kr](mailto:jinahpark@kaist.ac.kr), [khskhs@kaist.ac.kr](mailto:khskhs@kaist.ac.kr)
- **GitHub:** [github.com/SSTDV-Project](https://github.com/SSTDV-Project/)

## Acknowledgements

This work was supported by **Institute for Information & Communications Technology Promotion (IITP)** grant funded by **the Korea government (MSIT)** (No.00223446, Development of object-oriented synthetic data generation and evaluation methods).

## License

The website is built on the [AstroWind](https://github.com/arthelokyo/astrowind) template, and its source code is licensed under the MIT license. See the [LICENSE](./LICENSE.md) file for details.

<!-- The site is built with [Astro](https://astro.build/) + [Tailwind CSS](https://tailwindcss.com/) (based on the AstroWind template). All pages are served under a locale prefix (currently `en`); the root `/` redirects to the visitor's preferred language. -->
