<p align="center">
  <a href="https://geoeq.dev/download/"><img src="assets/download-card.png" alt="GeoEQ SPT Logs: the latest version is on geoeq.dev" width="100%"></a>
</p>

<h1 align="center">GeoEQ SPT Logs: free borehole log software</h1>

<p align="center">
  Make professional <b>SPT borehole logs</b> and <b>rock core logs</b> on Windows.<br>
  Type or import your field data, and get print-ready sheets with N-values, soil strata, <b>TCR, SCR and RQD</b>.
</p>

<p align="center">
  <a href="https://geoeq.dev/download/"><b>Download</b></a> ·
  <a href="https://geoeq.dev/download/">User manual</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="https://github.com/geoeq/SPT-Borelogs/discussions">Discussions</a> ·
  <a href="https://geoeq.dev/support/">Support</a>
</p>

---

## Get the latest version

**New versions are published on [geoeq.dev](https://geoeq.dev/download/), not on this page.**

1. Open **[geoeq.dev/download](https://geoeq.dev/download/)** and sign in, or make a free account.
2. Download the installer and run it. It is digitally signed and needs no administrator rights.
3. You need 64-bit Windows 10 or 11.

**Later updates come through the program.** From version 1.3 on, press **Update now** when a new version is announced. You do not sign in again.

| You have | How to get the latest version |
|---|---|
| Nothing yet | Download it from [geoeq.dev](https://geoeq.dev/download/) |
| 1.0, 1.1 or 1.2, installed | Download it once from [geoeq.dev](https://geoeq.dev/download/) and run it over your version |
| The portable ZIP | It is no longer made. Run the installer. Your project files open as before |
| 1.3 or later | Press **Update now** in the program |

The [Releases page](https://github.com/geoeq/SPT-Borelogs/releases) keeps versions 1.0 to 1.2 for reference.

## Screenshots

**Type on the left, see the sheet on the right**

<img src="assets/app-editor.png" alt="Borehole log editor with the SPT table on the left and the live borelog sheet on the right" width="100%">

**Night mode**

<img src="assets/app-night.png" alt="The borehole log editor in Night mode" width="100%">

**Bring in many boreholes at once, and check them first**

<img src="assets/app-import.png" alt="Import window that lists the boreholes found in a file, with a preview of the sheet" width="100%">

**All your projects in one place**

<img src="assets/app-dashboard.png" alt="Dashboard with projects, boreholes, logged depth and recent files" width="100%">

## What it does

- ✅ **Soil and rock on one log:** SPT down to refusal, then core runs with TCR, SCR and RQD
- ✅ **Live sheets:** strata symbols, samples, groundwater, lab values and the N-value curve are drawn as you type
- ✅ **Import:** AGS 4, DIGGS XML, Excel, CSV, text and JSON
- ✅ **One PDF for the whole project,** with your company name and logo
- ✅ **Metric or imperial units**
- ✅ **AI assistants, if you want them:** Claude, ChatGPT and others can check and prepare logs, and change nothing until you approve
- ✅ **Works offline:** your projects are files on your own computer

## Privacy

The program sends no project data. When you are online, it reads two small files from this repository: [`latest.json`](updates/latest.json) for new versions and [`ads.json`](updates/ads.json) for GeoEQ news and its pictures. It downloads an update from geoeq.dev only when you press **Update now**. If you connect an AI application, that application can read the projects you open to it. See the [privacy page](https://geoeq.dev/privacy/).

## FAQ

**Is it free?**
Yes. Version 1.x is free for commercial and personal use. The first download needs a free account on geoeq.dev.

**Is it an alternative to gINT, LogPlot or Excel templates?**
For borehole logs, yes. It makes clean logs with soil strata, lab values, the N-value curve and rock core recovery, with much less setup.

**Can I import my existing data?**
Yes. AGS 4 and DIGGS files are read directly. For Excel, CSV and text you match your column names once.

**Does it work offline?**
Yes. You need the internet only to download the program and its updates.

**What is RQD?**
Rock Quality Designation, proposed by Deere in 1964. For each core run
it is the combined length of intact, sound core pieces **100 mm (4 in)
or longer**, divided by the length of the run, as a percentage. It is
the figure that drives design, and it classifies rock like this:

| RQD % | Rock quality |
|---|---|
| 0 – 25 | Very poor |
| 25 – 50 | Poor |
| 50 – 75 | Fair |
| 75 – 90 | Good |
| 90 – 100 | Excellent |

GeoEQ SPT Logs colours the recovery bar by this scale — red very poor
through green excellent — so a weathered zone is visible before you read
a number.

**What is the difference between TCR, SCR and RQD?**
All three are the same fraction — recovered length ÷ run length — with a
progressively stricter definition of what counts:

- **TCR**, total core recovery: everything that came out of the barrel,
  rubble and fragments included.
- **SCR**, solid core recovery: only full-diameter solid cylinders.
- **RQD**: only sound pieces 100 mm or longer.

So **RQD ≤ SCR ≤ TCR**, always. The software uses that rule twice: it
draws all three as one nested bar instead of three columns, and it
reports a figure that breaks the order as the transcription error it is.

**What is the SPT N-value on the log?**
The Standard Penetration Test blow count: the sum of the 2nd and 3rd
150 mm increments. The software computes it from your blow counts (or
accepts a direct N) and plots it against depth. Where the driller hit
refusal, type the field notation — `50/75` for 50 blows over 75 mm — and
the sheet prints it instead of inventing a number; the profile breaks to
a refusal marker rather than drawing a point as if the test finished.

**Is there a macOS version?**
Not yet. One is planned.

## Questions and ideas

- **Found a problem?** [Tell us in Discussions](https://github.com/geoeq/SPT-Borelogs/discussions/new?category=q-a), with a screenshot if you can.
- **Missing something?** [Suggest it](https://github.com/geoeq/SPT-Borelogs/discussions/new?category=ideas). Rock coring, imperial units and refusal all came from users.
- **Does it save you time?** Star this repository, so other engineers can find it.

## Citation

> Malo, R. C., & Qiu, T. (2026). *GeoEQ SPT Logs* (Version 1.3.0) [Computer software]. GeoEQ. https://github.com/geoeq/SPT-Borelogs

GitHub's **Cite this repository** button gives the same entry as BibTeX.

---

<p align="center">
© GeoEQ · <a href="https://geoeq.dev">geoeq.dev</a><br>
The source code is not published here. Please do not redistribute the program without permission.
</p>
