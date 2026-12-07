# SciLifeLab Training Webpage Template

The SciLifeLab Training Webpage Template is a Quarto-based template for
creating, publishing and maintaining FAIR, reusable training websites
with GitHub Pages.

The published template is available at:

**[SciLifeLab Training Webpage Template](https://scilifelab-training.github.io/scilifelab-training-template/)**

The template provides:

- a **landing page** with general information about a training, in the
  `landing/` folder;
- the **training instance** you're preparing: one time the training is
  given, with its overview, schedule, content and information pages, in
  the main folder of the repository;
- **release tags** to publish each training instance: a tag such as
  `v2706.1` publishes the training instance of June 2027 to its own
  folder on GitHub Pages, and keeps it there as it was at that tag;
- citation, archiving and discovery metadata (`CITATION.cff`,
  `.zenodo.json` and Bioschemas) generated from the same data files.

Everything is on the `main` branch. There are no branches per training
instance: each published training instance is a release tag.

> [!IMPORTANT]
> **You only edit a few things:**
>
> 1. **`README.md`**: a few short sections, after replacing this README
>    with the [README template](docs/_template-README.md).
> 2. **`data/`**: the information about the training instance, such as
>    the description, dates, team and schedule.
> 3. **`content/`**: the training materials, one folder per module.
> 4. **`instructors/`**: notes for instructors: timing, preparation and
>    teaching notes for each module.
> 5. **`landing/data/`**: the information about the training as a
>    whole, for the landing page.
>
> Everything else (the website layout, styling and scripts) works as it
> is. `CITATION.cff` and `.zenodo.json` are generated automatically from
> the data files: do not edit them by hand.

## User Guide

New to the template? See the **[SciLifeLab Training Webpage Template User Guide](https://scilifelab-training.github.io/scilifelab-training-template-user-guide/)**.

The User Guide provides step-by-step instructions for:

- creating your own copy of the template and previewing it on your computer;
- setting up the landing page;
- setting up a training instance, adding your materials, and publishing it with a release tag;
- preparing your training materials for publication, citation, and reuse following FAIR principles.

## How publishing works

| What | Where in the repository | Published when | Published at |
|---|---|---|---|
| Landing page | `landing/` | you push a change to `landing/` on `main` | the root of the website |
| Training instance | the main folder | you push a release tag `vYYMM.N`, for example `v2706.1` | its own folder, for example `/2706/` |
| Example training instance `0000` | the main folder | you push to `main`, while `website.instance` is `"0000"` | `/0000/` |

The YYMM part of a release tag must match `website.instance` in
`data/website.yml`. A push to `main` builds the training instance, to
check it, and updates the generated files, but does not publish it.

Each new release tag of the same training instance (`v2706.2`,
`v2706.3`, ...) publishes it again, as it is at that tag. A training
instance you've published stays online as it was, also after you've
started preparing the next one on `main`.

## Setting up your training

When you start using the template for your own training:

1. In `landing/data/website.yml` and in `data/website.yml`, set
   `template: false`. This removes the template banners, and makes
   `CITATION.cff` and `.zenodo.json` describe your training instead of
   the template.
2. In `data/website.yml`, set `instance` to the year and month of your
   first training instance as YYMM, for example `"2706"` for June 2027.
3. Replace this README with the [README template](docs/_template-README.md):
   copy the contents of `docs/_template-README.md` over `README.md`, and
   fill in the parts marked "Write this yourself". The other parts are
   filled in automatically from your data files.
4. Fill in the data files in `landing/data/` and `data/`, the content
   pages in `content/` and the instructor notes in `instructors/`.
5. Add the training instance to `landing/data/instances.yml`, so the
   landing page links to it. Publishing a training instance does not do
   this automatically.
6. Push to `main`. GitHub Actions publishes the landing page, builds the
   training instance and updates the generated files.
7. When the training instance is ready to be published, sync with
   GitHub, so you have the updated generated files, then create and push
   a release tag:

   ```bash
   git pull
   git tag v2706.1
   git push origin v2706.1
   ```

   GitHub Actions publishes the website to `gh-pages/2706/`.

You can then delete the `_template/` folder: it contains the citation
information of the template itself, which is only used while
`template` is `true`.

## The next training instance

When you give the training again, keep working on `main`:

1. In `data/website.yml`, set `instance` to the new year and month,
   for example `"2711"`.
2. In `data/course.yml`, under `reuse`, empty `version_doi` and
   `release_date`: they belong to the earlier training instance.
3. Update the data files, materials and instructor notes.
4. Add the new training instance to `landing/data/instances.yml`, and
   mark it as current.
5. Publish it with a release tag, for example `v2711.1`.

To fix something in a training instance you've already published,
create a branch from its latest release tag, fix it there, and publish
it with the next tag, for example `v2706.2`:

```bash
git switch -c fix-2706 v2706.1
# make and commit your changes
git tag v2706.2
git push origin v2706.2
```

## FAIRification: DOIs and Zenodo

Each training has one concept DOI, and every training instance you
archive on Zenodo is a new version of it, with its own version DOI.

Zenodo only archives GitHub **releases**, not plain tags. So you can
push as many tags as you need to publish fixes to the website, and
make a GitHub release only when you want to archive the training
instance on Zenodo.

1. **One-time setup:** a repository owner switches the repository on in
   the GitHub section of their Zenodo account.
2. On GitHub, create a release from the latest release tag of the
   training instance, for example `v2706.1`. Zenodo archives it and
   assigns a version DOI.
3. Add the DOIs and release date to `reuse` in `data/course.yml`:
   `doi` (the "Cite all versions" DOI, after the first release only),
   `version_doi` and `release_date`. Add `doi` and `release_date` to
   `landing/data/course.yml` too.

Never create a release from a tag of the example training instance
(`v0000.N`).

## Working locally

The website is built with [Quarto](https://quarto.org/).

After cloning the repository, create and activate the Python virtual
environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Preview the training instance with:

```bash
python scripts/preview.py
```

Preview the landing page with:

```bash
python scripts/preview_landing.py
```

Each builds the generated files, starts the preview, and updates it
whenever you save a data file. Stop it with Ctrl+C.

## Development and maintenance

Technical documentation for developers and maintainers of the template
is available in [`docs/_developer-SPEC.md`](docs/_developer-SPEC.md)
(the training instance) and [`docs/developer/`](docs/developer/) (the
landing page). This includes the architecture, validation, generated
files and deployment.

<!-- generated:contributors -->
## Contributors

| Name | Role | Author | ORCID | Affiliation |
|------|------|--------|-------|-------------|
| Ineke Luijten | Founder | Yes | [0000-0001-5768-275X](https://orcid.org/0000-0001-5768-275X) | SciLifeLab Training Hub |
| Nina Norgren | Founder | Yes | [0000-0002-3823-1555](https://orcid.org/0000-0002-3823-1555) | SciLifeLab Training Hub |
| Dimitris Panouris | Founder | Yes | [0009-0005-2282-2982](https://orcid.org/0009-0005-2282-2982) | SciLifeLab Training Hub |

Only authors are credited in the [citation](#citation), and as creators on Zenodo.
<!-- /generated:contributors -->

## Contributing to the template

We welcome feedback and contributions to the template itself, such as
bug reports, ideas for new features, and improvements to the layout,
scripts or documentation.

- **Report a problem or suggest an improvement:** open an issue in the
  [template repository](https://github.com/SciLifeLab-Training/scilifelab-training-template/issues).
- **Propose a change:** fork the
  [template repository](https://github.com/SciLifeLab-Training/scilifelab-training-template)
  and open a pull request against `main`.

The [CONTRIBUTING.md](CONTRIBUTING.md) file in this repository is part
of the template: it explains how to contribute to a **training** made
with the template, not to the template itself.

<!-- generated:citation -->
## Citation

If you use this software, please cite it as:

> Luijten, I.; Norgren, N.; Panouris, D. SciLifeLab Training Webpage Template. Version 1.0.0-alpha. https://scilifelab-training.github.io/scilifelab-training-template/

Citation metadata is available in [CITATION.cff](CITATION.cff).
<!-- /generated:citation -->

## Licence

Unless otherwise stated, the SciLifeLab Training Webpage Template is
licensed under the
[Creative Commons Attribution 4.0 International (CC BY 4.0) licence](https://creativecommons.org/licenses/by/4.0/).
