# Quick Start - Ham Radio MRC Repository

## For Repository Maintainers

### Publishing to GitHub (First Time)

**1. Review the content:**
```bash
cd /home/merv/Public2/claude-code/ham-radio-mrc
ls -R
```

**2. Initialize Git repository:**
```bash
git init
git add .
git commit -m "Initial commit: IC-7300, FT-891, G90 MRCs with community framework

- Complete MRC procedures for 3 transceivers
- IC-7300: Monthly, quarterly, annual + encoder failure mode
- FT-891: Monthly inspection
- G90: Monthly inspection
- Contributor guidelines and templates
- CC BY-SA 4.0 license"
```

**3. Create GitHub organization (recommended):**
- Go to https://github.com
- Click your profile icon → Your organizations → New organization
- Name: `ham-radio-mrc` (or similar)
- This makes it clear it's a community project

**4. Create repository on GitHub:**
- In your organization, click "New repository"
- Name: `ham-radio-mrc`
- Description: "Community-maintained preventive maintenance procedures for amateur radio equipment"
- Public repository
- Don't initialize with README (we already have one)

**5. Push to GitHub:**
```bash
git remote add origin https://github.com/YOUR-ORG/ham-radio-mrc.git
git branch -M main
git push -u origin main
```

**6. Configure repository:**
- Settings → Features → Enable Discussions
- Settings → Features → Enable Issues
- Add topics: `amateur-radio`, `ham-radio`, `maintenance`, `documentation`

**7. Announce to community:**
- Start with one or two forums
- QRZ Forums (Equipment section)
- Reddit r/amateurradio
- Your local club

---

## For Operators Using This Repository

### Getting Your Equipment MRCs

**Browse by manufacturer:**
- Icom: `/transceivers/icom/`
- Yaesu: `/transceivers/yaesu/`
- Xiegu: `/transceivers/xiegu/`

**Example - IC-7300:**
1. Read: `transceivers/icom/ic-7300/MRC-IC7300-001-monthly-inspection.md`
2. Print or save to phone
3. Follow checkbox procedure
4. Record results in maintenance log

### Setting Up Tracking Spreadsheet

**Use Google Sheets templates:**
1. Go to main project directory
2. Find `MRC_Template_Sheet[1-5].csv` files
3. Follow `MRC_GOOGLE_SHEETS_SETUP.md` instructions
4. Import CSVs into Google Sheets
5. Customize for your equipment

**Time investment:** 15-20 minutes setup, 5 minutes per week updates

---

## For Contributors

### Adding Your Equipment

**1. Choose equipment you know well:**
- Your primary transceiver
- Equipment you've maintained for years
- Equipment you've repaired

**2. Research:**
- Read user manual (maintenance section)
- Search forums for common issues
- Review YouTube repair videos
- Check manufacturer service bulletins

**3. Copy template:**
```bash
cp templates/MRC-template.md transceivers/[manufacturer]/[model]/MRC-[MODEL]-001-monthly.md
```

**4. Fill in template:**
- Follow inline instructions
- Use checkbox format
- Include real-world time estimates
- Add safety warnings
- Write troubleshooting section

**5. Submit:**
- Fork repository
- Create branch
- Add your MRC
- Create pull request

OR

- Open GitHub issue
- Title: "New MRC: [Equipment]"
- Paste content
- We'll add it for you

**See CONTRIBUTING.md for complete details.**

---

## Directory Structure

```
ham-radio-mrc/
│
├── README.md              ← Start here
├── CONTRIBUTING.md        ← How to help
├── LICENSE                ← CC BY-SA 4.0
│
├── transceivers/          ← Radio equipment
│   ├── icom/
│   ├── yaesu/
│   └── xiegu/
│
├── antennas/              ← Antenna systems (TBD)
├── power-systems/         ← Batteries, solar (TBD)
├── test-equipment/        ← Analyzers, meters (TBD)
│
└── templates/             ← For contributors
    ├── MRC-template.md
    └── failure-mode-template.md
```

---

## Quick Links

**Main documentation:**
- [README](README.md) - Project overview
- [CONTRIBUTING](CONTRIBUTING.md) - How to contribute
- [CONTRIBUTORS](CONTRIBUTORS.md) - Credits

**Equipment:**
- [IC-7300 MRCs](transceivers/icom/ic-7300/)
- [FT-891 MRCs](transceivers/yaesu/ft-891/)
- [G90 MRCs](transceivers/xiegu/g90/)

**Templates:**
- [MRC Template](templates/MRC-template.md)
- [Failure Mode Template](templates/failure-mode-template.md)

**System documentation (main directory):**
- `MAINTENANCE_CARDS_SYSTEM.md` - Complete MRC system
- `MRC_GOOGLE_SHEETS_SETUP.md` - Spreadsheet guide
- `COMMUNITY_MRC_PROJECT.md` - Full vision

---

## Current Status

**Equipment covered:** 3 transceivers (IC-7300, FT-891, G90)
**Total MRCs:** 7
**Failure modes:** 1 (IC-7300 encoder)
**Contributors:** 1 (need more!)

**Help us grow!** Contribute MRCs for your equipment.

---

## Contact

- **GitHub Issues:** For bug reports, suggestions
- **GitHub Discussions:** For questions, ideas
- **Email:** [maintainer email]

---

**73!**
