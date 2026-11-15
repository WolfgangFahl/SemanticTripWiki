# SemanticTripWiki

Document your trips in your own [Semantic MediaWiki](https://www.semantic-mediawiki.org): trips as ordered legs between locations - by bike, train, ferry, bus, car, plane or on foot - with a map of the legs. Set up with one line.

| | |
| :--- | :--- |
| **PyPi** | [![PyPI Status](https://img.shields.io/pypi/v/SemanticTripWiki.svg)](https://pypi.python.org/pypi/SemanticTripWiki/) [![License](https://img.shields.io/github/license/WolfgangFahl/SemanticTripWiki.svg)](https://www.apache.org/licenses/LICENSE-2.0) [![pypi](https://img.shields.io/pypi/pyversions/SemanticTripWiki)](https://pypi.org/project/SemanticTripWiki/) [![format](https://img.shields.io/pypi/format/SemanticTripWiki)](https://pypi.org/project/SemanticTripWiki/) [![downloads](https://img.shields.io/pypi/dd/SemanticTripWiki)](https://pypi.org/project/SemanticTripWiki/) |
| **GitHub** | [![Github Actions Build](https://github.com/WolfgangFahl/SemanticTripWiki/actions/workflows/build.yml/badge.svg)](https://github.com/WolfgangFahl/SemanticTripWiki/actions/workflows/build.yml) [![Release](https://img.shields.io/github/v/release/WolfgangFahl/SemanticTripWiki)](https://github.com/WolfgangFahl/SemanticTripWiki/releases) [![Contributors](https://img.shields.io/github/contributors/WolfgangFahl/SemanticTripWiki)](https://github.com/WolfgangFahl/SemanticTripWiki/graphs/contributors) [![Last Commit](https://img.shields.io/github/last-commit/WolfgangFahl/SemanticTripWiki)](https://github.com/WolfgangFahl/SemanticTripWiki/commits/) [![GitHub issues](https://img.shields.io/github/issues/WolfgangFahl/SemanticTripWiki.svg)](https://github.com/WolfgangFahl/SemanticTripWiki/issues) [![GitHub closed issues](https://img.shields.io/github/issues-closed/WolfgangFahl/SemanticTripWiki.svg)](https://github.com/WolfgangFahl/SemanticTripWiki/issues/?q=is%3Aissue+is%3Aclosed) |
| **Code** | [![style-black](https://img.shields.io/badge/%20style-black-000000.svg)](https://github.com/psf/black) [![imports-isort](https://img.shields.io/badge/%20imports-isort-%231674b1)](https://pycqa.github.io/isort/) |
| **Docs** | [![API Docs](https://img.shields.io/badge/API-Documentation-blue)](https://WolfgangFahl.github.io/SemanticTripWiki/) [![formatter-docformatter](https://img.shields.io/badge/%20formatter-docformatter-fedcba.svg)](https://github.com/PyCQA/docformatter) [![style-google](https://img.shields.io/badge/%20style-google-3666d6.svg)](https://google.github.io/styleguide/pyguide.html#s3.8-comments-and-docstrings) |

## Demo
[stw.bitplan.com](https://stw.bitplan.com) - the e-bike trip from Bari to Ljubljana, October and November 2026

## Setup
```bash
curl -fsSL https://raw.githubusercontent.com/WolfgangFahl/SemanticTripWiki/main/scripts/setup | bash
```
Runs on macOS and Linux with bash, curl and docker with docker compose; the setup checks these first and tells you how to install what is missing. The result is a local [Canasta](https://canasta.wiki) wiki with the trip model ready to fill. Details on [SemanticTripWiki](https://wiki.bitplan.com/index.php/SemanticTripWiki).

## How this wiki was made
SemanticTripWiki is an example of [Reel Driven Development](https://wiki.bitplan.com/index.php/Reel_Driven_Development): instead of a written specification, a recorded walk through the earlier trip wikis - a reel - specifies what the wiki has to do.
1. the reel [2026-09-11 TripContext](https://rdd.bitplan.com/reels/2026-09-11-TripContext/) specifies trips, legs and locations with maps
2. the model is the [TripContext](https://contexts.bitplan.com/index.php/TripContext), kept as SiDIF in [sidif](sidif)
3. [ypgen](https://wiki.bitplan.com/index.php/Ypgen) generates the wiki pages from the model into [wikibackup](wikibackup)
4. [scripts/setup](scripts/setup) sets up the wiki and restores these pages

Every issue points to the reel that specifies or shows it.

## Documentation
[Wiki](https://wiki.bitplan.com/index.php/SemanticTripWiki)

### Authors
* [Wolfgang Fahl](http://www.bitplan.com/Wolfgang_Fahl)
