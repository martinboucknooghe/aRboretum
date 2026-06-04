
<!-- README.md is generated from README.Rmd. Please edit that file -->

# aRboretum <img src="inst/figures/aRboretum_hex_sticker.png" align="right" alt="" width="120" />

<!-- badges: start -->

[![Codecov test
coverage](https://codecov.io/gh/DBOSlab/aRboretum/graph/badge.svg)](https://app.codecov.io/gh/DBOSlab/aRboretum)
[![Test
Coverage](https://github.com/DBOSlab/aRboretum/actions/workflows/test-coverage.yaml/badge.svg)](https://github.com/DBOSlab/aRboretum/actions/workflows/test-coverage.yaml)
[![CRAN
Downloads](https://cranlogs.r-pkg.org/badges/grand-total/aRboretum)](https://cran.r-project.org/package=aRboretum)
[![R-CMD-check](https://github.com/DBOSlab/aRboretum/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/DBOSlab/aRboretum/actions/workflows/R-CMD-check.yaml)
[![License:
MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
<!-- badges: end -->

`aRboretum` is an R package for generating interactive, multilingual
audio-enhanced HTML labels for botanical and living plant collections.
It extracts species data from taxonomic databases ([Flora e Funga do
Brasil](https://floradobrasil.jbrj.gov.br/) and [Plants of the World
Online](https://powo.science.kew.org/)), handles synonym resolution,
generates natural language descriptions, and produces standalone HTML
files with audio playback capabilities.

## Key features

- 🎵 **Dual audio support** - Personal recordings OR text-to-speech
- 🌐 **Multilingual** - Portuguese, English, French, Spanish
- 🗺️ **Interactive maps** - World and Brazil state-level distribution
- 🔍 **Searchable index** - Real-time filtering of species collection
- 📊 **Data mining** - Automatic extraction from FFB and POWO databases
- 🎨 **Customizable branding** - Add institutional logos
- 📱 **Responsive design** - Works on mobile and desktop
- 🚀 **Ready to deploy** - Complete website in one folder, no build step
  needed

Designed to expedite label production for arboreta, botanical gardens,
herbaria, and living plant collections.

## Installation

You can install the development version of `aRboretum` from
[GitHub](https://github.com/DBOSlab/aRboretum) with:

``` r
# install.packages("devtools")
devtools::install_github("DBOSlab/aRboretum")
```

``` r
library(aRboretum)
```

## Usage

The package provides three main functions:

- `arboretum_data_miner()` - Retrieves species data from taxonomic
  databases
- `arboretum_personal_audios()` - Creates folders for custom audio
  recordings
- `arboretum_labels()` - Generates interactive HTML labels with audio
- `arboretum_minisite` - Creates a multilingual index page for all
  species

#### *1. `arboretum_data_miner`: Extracting species data from taxonomic databases*

The following code retrieves species information from both Flora e Funga
do Brasil (FFB) and Plants of the World Online (POWO), handling synonym
resolution and merging data from both sources into a single dataframe.

``` r
library(aRboretum)

# Extract data for multiple species
spp_list <- c("Euterpe edulis", "Paubrasilia echinata", "Coffea arabica")

species_data <- arboretum_data_miner(
  spp_list = spp_list,
  verbose = TRUE,
  save = TRUE,
  format = "xlsx",
  filename = "my_species_data",
  dir = "extracted_data"
)
```

The resulting dataframe includes:

- Taxonomic information (family, accepted name, authorship)
- Distribution data (countries, Brazilian states, phytogeographic
  domains)
- Conservation status (IUCN from POWO)
- Endemism and establishment means
- Vegetation types and habitat information
- URLs to FFB and POWO species pages

#### *2. `arboretum_personal_audios`: Setting up custom audio recordings*

Create folder structure and phrase files for personal audio recordings:

``` r
library(aRboretum)

# Create folders for personal audio recordings
arboretum_personal_audios(
  data_path = "extracted_data/my_species_data.xlsx",
  printed_lang = c("pt", "en", "fr", "es"),
  verbose = TRUE
)
```

This creates:

- Language-specific folders for each species
  (FAMILY_Genus_species_LANG/)
- A *species_phrases.txt* file with descriptive phrases for recording
  scripts

To add your own recordings: Simply place MP3/WAV files in the
corresponding language folders. The system will automatically prioritize
your recordings over synthesized speech!

#### *3. `arboretum_labels`: Generating audio-enhanced HTML labels*

Once you have your species data (either from `arboretum_data_miner` or
your own prepared dataframe), you can generate interactive HTML labels
with text-to-speech functionality, or automatically use personal
recordings when available:

``` r
library(aRboretum)

# Generate HTML labels (will use personal recordings if found)
arboretum_labels(
  data_path = "extracted_data/my_species_data.csv",
  personal_audio_dir = "arboretum_personal_audios",  # optional, defaults to this
  printed_lang = c("pt", "en", "fr", "es"),
  rate = 0.95,   # speech rate (ignored for personal audio)
  pitch = 1,     # speech pitch (ignored for personal audio)
  volume = 1,    # speech volume (ignored for personal audio)
  path_to_logo = "jbrj_logo.png",  # optional
  logo_url = "https://www.jbrj.gov.br",   # optional
  verbose = TRUE,
  dir = "html_species_labels"
)
```

Features of generated HTML labels:

🌍 Interactive maps - Distribution maps at global and Brazil state
levels  
🎤 Dual audio - Plays personal recordings if available, falls back to
TTS  
🎵 Visual feedback - Button shows “🎵 Personal Recording” when
available  
🌐 Language selection - Switch between Portuguese, English, French,
Spanish  
⏹️ Stop control - Cancel audio playback at any time  
📝 Text preview - Displays spoken text  
🎨 Branding - Optional institutional logo with hyperlink  
📱 Responsive design - Works on all devices

#### *4. `arboretum_minisite`: Creating a multilingual species index*

After generating your species labels, create a beautiful, searchable
index page that lists all species with real-time filtering and
multilingual interface:

``` r
# Create an index page for all your species labels
arboretum_minisite(
  labels_dir = "html_species_labels",
  site_title = "My Botanical Garden Collection",
  printed_lang = c("pt", "en", "fr", "es"),
  group_by_family = TRUE,
  logo = "garden_logo.png",
  logo_url = "https://www.mybotanicalgarden.org",
  verbose = TRUE
)
```

This creates an index.html file with:

🔍 Real-time search - Filter species by name or family  
🌐 Multilingual interface - Toggle between Portuguese, English, French,
Spanish  
📊 Species counter - Shows filtered/total species  
🏷️ Family grouping - Organizes species by family (optional)  
📱 Responsive design - Works on all devices  
🔗 Direct links - Click any card to open its full species label  

## Complete workflow example

Here’s a complete example from data extraction to custom audio labels:

``` r
# Step 1: Extract species data
my_species <- c(
  "Euterpe edulis",
  "Paubrasilia echinata",
  "Coffea arabica",
  "Luetzelburgia bahiensis"
)

species_data <- arboretum_data_miner(
  spp_list = my_species,
  verbose = TRUE,
  save = TRUE,
  format = "xlsx",
  filename = "my_garden_plants",
  dir = "data"
)

# Step 2: Create folder structure for personal audio
arboretum_personal_audios(
  data_path = "data/my_garden_plants.xlsx",
  printed_lang = c("pt", "en"),
  verbose = TRUE
)

# Step 3: Add your own recordings!
# Place files like:
#   arboretum_personal_audios/ARECACEAE_Euterpe_edulis_EN/my_recording.mp3
#   arboretum_personal_audios/ARECACEAE_Euterpe_edulis_PT/gravacao_pessoal.wav

# Step 4: Generate HTML labels (automatically uses your recordings)
arboretum_labels(
  data_path = "data/my_garden_plants.xlsx",
  printed_lang = c("pt", "en"),
  rate = 0.9,
  path_to_logo = "my_garden_logo.png",
  dir = "labels"
)

# Step 5: Create a multilingual minisite index
arboretum_minisite(
  labels_dir = "labels",
  site_title = "My Botanical Garden Collection",
  printed_lang = c("pt", "en"),
  group_by_family = TRUE,
  logo = "my_garden_logo.png",
  verbose = TRUE
)

# Step 6: Deploy to GitHub Pages
# Copy the entire 'labels' folder to your GitHub Pages repository
# The index.html file will automatically show all species!

# Labels are now available in the 'labels' directory
# Open in any modern browser to see distribution maps and hear your recordings!
```

## What Happens When You Open index.html?

Landing page loads - Shows all species with search bar and language
selector User searches - Real-time filtering without page reload Clicks
a species card - Opens individual label with:

- Interactive distribution maps
- Audio playback (personal recording or TTS)
- Language switching
- Species description

## Mobile-Friendly & QR Code Ready

The site is fully responsive and works on:

📱 Smartphones (iOS, Android)  
💻 Tablets and laptops  
🖥️ Desktop computers  
For QR codes at your botanical garden:

Point QR codes to individual species URLs:
<https://your-domain.com/ARECACEAE_Euterpe_edulis_label.html> Visitors
scan → instantly see the species label with audio!

## Complete Deployment Example

Here’s everything you need to go from R to live website:

``` r
# 1. Generate your species labels
arboretum_labels(
  data_path = "my_species.csv",
  dir = "my_website",  # This becomes your website folder!
  printed_lang = c("pt", "en")
)

# 2. Create the index page
arboretum_minisite(
  labels_dir = "my_website",  # Same folder as above
  site_title = "My Botanical Collection",
  printed_lang = c("pt", "en")
)

# 3. Your website is ready in the 'my_website' folder!
#    Just upload the ENTIRE 'my_website' folder to any web host.

# 4. Optional: Deploy to GitHub Pages from R
system("cd my_website && git add . && git commit -m 'Deploy' && git push")
```

## Important Notes for Deployment

⚠️ CRITICAL: When uploading, ensure you upload:

- index.html (the main page)
- All \*\_label.html files (individual species pages)
- All \*\_files/ folders (these contain map dependencies)
- The \*\_files/ folders are essential for interactive maps to work.
  Without them, the Leaflet maps will not display!

## Input data requirements

The input data for `arboretum_labels()` must include the following
columns (as produced by `arboretum_data_miner()`):

| Column                  | Description                            |
|-------------------------|----------------------------------------|
| `taxonName`             | Scientific name of the species         |
| `family`                | Botanical family name                  |
| `vernacularName`        | Common name(s), pipe-separated         |
| `country`               | Country of occurrence                  |
| `endemismBrazil`        | Endemism status in Brazil              |
| `establishmentMeans`    | Origin status (Native/Cultivated/etc.) |
| `stateProvince`         | Brazilian state(s), pipe-separated     |
| `phytogeographicDomain` | Biome(s), pipe-separated               |
| `vegetationType`        | Vegetation type(s), pipe-separated     |

## Browser requirements

The generated HTML files require a modern web browser with Web Speech
API support:

- ✅ Google Chrome (recommended for best voice selection)
- ✅ Microsoft Edge
- ✅ Apple Safari
- ✅ Mozilla Firefox (recent versions)

The speech synthesis feature works offline after the page is initially
loaded.

## Audio format support

Personal audio recordings support multiple formats:

- MP3 (recommended for best compatibility)
- WAV
- M4A
- OGG
- FLAC

## Citation

If you use `aRboretum` in your work, please cite:

``` text
Boucknooghe, M. & Cardoso, D. (2025). aRboretum:
Generate Multilingual Audio-Enhanced Labels for Plant Collections.
R package version 1.0.0.
https://github.com/DBOSlab/aRboretum
```

## Documentation

Full function documentation and articles are available at the
`aRboretum` [website](https://dboslab.github.io/aRboretum-website/).

## License

This package is licensed under the MIT License. See the `LICENSE` file
for details.

## Authors

- **Martin Boucknooghe** — Author, Creator Université de Montpellier  
  ORCID: 0000-0001-7072-2656
- **Domingos Cardoso** — Author, Creator, Copyright holder  
  Rio de Janeiro Botanical Garden  
  ORCID: 0000-0001-7072-2656

## Acknowledgments

The package uses data from:

- [Flora e Funga do Brasil](https://floradobrasil.jbrj.gov.br/)
- [Plants of the World Online (POWO)](https://powo.science.kew.org/)

## Contributing

Contributions are welcome! Please feel free to submit issues and pull
requests on the GitHub repository.
