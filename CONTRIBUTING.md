# Contributing to Ham Radio MRC Repository

Thank you for your interest in contributing! This repository thrives on community knowledge.

## How to Contribute

### 1. Share Your Equipment MRCs

**We need MRCs for:**
- Your favorite transceiver
- VHF/UHF mobiles and handhelds
- Amplifiers
- Antenna systems
- Test equipment
- Power systems
- Portable/POTA/SOTA setups

### 2. Document Failure Modes

**Share your repair experience:**
- What failed?
- How did it fail? (symptoms)
- What caused it?
- How did you fix it?
- Could maintenance have prevented it?

### 3. Improve Existing MRCs

**Your experience matters:**
- Time estimates off? Update them
- Found better tools? Share them
- Discovered easier procedure? Document it
- Photos or diagrams? Add them

---

## Creating an MRC

### Step 1: Use the Template

Copy `/templates/MRC-template.md` and fill in:

```markdown
# MRC-[EQUIPMENT]-[NUMBER]: [Task Name]

**Equipment:** [Make/Model]
**Component:** [What you're maintaining]
**Task:** [Brief description]
**Interval:** [How often]
**Estimated Time:** [Realistic time in minutes]
**Skill Level:** Beginner / Intermediate / Advanced
**Last Updated:** [Date]
```

### Step 2: Write Clear Procedures

**Use checkbox format:**

```markdown
☐ **1.1** Turn off radio
☐ **1.2** Disconnect power cable
☐ **1.3** Wait 30 seconds for capacitor discharge
```

**Why checkboxes?**
- Operators can print and check off steps
- Clear, unambiguous actions
- Prevents skipping critical steps

### Step 3: Include All Sections

**Every MRC should have:**
1. **Purpose** - Why this maintenance matters
2. **Tools Required** - Complete tool list
3. **Safety Notes** - Critical warnings
4. **Procedure** - Step-by-step with checkboxes
5. **Acceptance Criteria** - How to know if you passed
6. **Troubleshooting** - Common issues and fixes
7. **Next Maintenance** - What comes after this

### Step 4: Add Failure Modes (If Applicable)

If your equipment has known failure modes:

1. Copy `/templates/failure-mode-template.md`
2. Document the failure comprehensively
3. Link from your MRC

---

## Research Process for New Equipment

### Where to Find Information

#### 1. User Manuals
- Download from manufacturer website
- Look for "Maintenance" or "Care and Cleaning" sections
- Note recommended intervals

#### 2. Service Manuals
- Often available on eServiceInfo, manualslib, or through dealers
- Contains internal diagrams
- Documents disassembly procedures
- Lists common failures

#### 3. Forum Mining
- QRZ Forums (equipment-specific subforums)
- eHam Reviews (read user comments)
- Reddit r/amateurradio (search equipment name)
- Facebook groups (equipment-specific groups)
- Yahoo Groups (older equipment)

**What to look for:**
- "My [equipment] stopped working..."
- "How do I clean..."
- "Known issues with..."
- "Maintenance tips for..."

#### 4. YouTube Research
- Search "[equipment] repair"
- Search "[equipment] maintenance"
- Search "[equipment] teardown"
- Note tools used, procedures shown

#### 5. Club Newsletters and Elmers
- Local club members with same equipment
- Ask about maintenance practices
- Learn from their failures

#### 6. Manufacturer Tech Support
- Call or email with questions
- "What are common maintenance tasks?"
- "What fails most often?"
- "What's your recommended maintenance schedule?"

### Documenting Your Research

Create a research notes file while you work:

```markdown
# Research Notes - [Equipment]

## Sources Consulted
- User manual (link)
- Service manual (link)
- QRZ forum thread (link)
- YouTube video (link)

## Common Failures Found
1. [Failure] - mentioned by 5 users
2. [Failure] - mentioned by 3 users

## Maintenance Recommendations
- User manual says: [quote]
- Forum consensus: [summary]
- Service manual procedure: [reference]

## Time Estimates
- User A: 20 minutes
- User B: 30 minutes
- Average: 25 minutes
```

---

## Contribution Workflow

### Option 1: GitHub Pull Request (Preferred)

1. **Fork the repository**
   ```bash
   # On GitHub: Click "Fork" button
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/ham-radio-mrc.git
   cd ham-radio-mrc
   ```

3. **Create a branch**
   ```bash
   git checkout -b add-ft991a-mrcs
   ```

4. **Add your MRCs**
   ```bash
   mkdir -p transceivers/yaesu/ft-991a
   cp templates/MRC-template.md transceivers/yaesu/ft-991a/MRC-FT991A-001-monthly.md
   # Edit the file...
   ```

5. **Commit your changes**
   ```bash
   git add transceivers/yaesu/ft-991a/
   git commit -m "Add FT-991A monthly, quarterly, and annual MRCs"
   ```

6. **Push to your fork**
   ```bash
   git push origin add-ft991a-mrcs
   ```

7. **Create Pull Request**
   - Go to GitHub
   - Click "New Pull Request"
   - Describe what you added
   - Submit!

### Option 2: GitHub Issue

**Not comfortable with Git?**

1. Go to repository Issues tab
2. Click "New Issue"
3. Title: "New MRC: [Equipment] [Task]"
4. Paste your MRC content in issue body
5. Submit

We'll add it for you and credit you as contributor.

### Option 3: Email Submission

**Really not comfortable with GitHub?**

1. Write your MRC in a text editor
2. Email to: [maintainer email]
3. Subject: "MRC Contribution - [Equipment]"
4. Attach or paste MRC

We'll add it and credit you.

---

## Quality Guidelines

### Writing Style

**Do:**
- ✅ Write in active voice ("Turn off radio" not "Radio should be turned off")
- ✅ Use numbered steps with checkboxes
- ✅ Include specific values (50W, 90 days, 14.200 MHz)
- ✅ Explain WHY when not obvious ("prevents oxidation", "extends life")
- ✅ Give realistic time estimates (not idealized)
- ✅ Include troubleshooting for common issues

**Don't:**
- ❌ Use vague terms ("adjust as needed", "check occasionally")
- ❌ Skip safety warnings
- ❌ Assume knowledge (explain technical terms)
- ❌ Overestimate operator skill (procedures should be followable)

### Time Estimates

**Be realistic:**
- Include setup time
- Include tool gathering time
- Include documentation time
- Based on operator with basic skills, not expert

**Example:**
- Expert time: 20 minutes
- **Document as:** 30 minutes (allows for first-time learning)

### Safety Warnings

**Always include:**
- Power disconnection requirements
- ESD precautions (if case opened)
- Electrical hazards (voltage, capacitor discharge)
- Chemical hazards (solvents, cleaners)
- Mechanical hazards (sharp edges, pinch points)
- RF exposure (dummy loads, low power)

**Format:**
```markdown
⚠️ **WARNING: [Specific hazard and consequence]**
```

### Photos and Diagrams

**Highly encouraged!**

- Before/after photos (show improvement)
- Connector closeups (help identification)
- Tool photos (show what's needed)
- Procedure photos (demonstrate technique)
- Diagrams (annotate key components)

**Requirements:**
- Your own photos (or permission to use)
- Clear, well-lit, in focus
- Annotated if needed (arrows, labels)
- Reasonable file size (<2MB per image)

**Format:**
```markdown
![Description](images/filename.jpg)
```

---

## Failure Mode Documentation

### Template Structure

Use `/templates/failure-mode-template.md`:

```markdown
# [Equipment] [Component] Failure

**Component:** [Specific part that fails]
**Failure Rate:** [Percentage or "Common"/"Rare"]
**Severity:** Low / Medium / High / Critical
**Repair Cost:** [Parts + labor estimate]
**Preventability:** [How much maintenance helps]

## Summary
[1-2 paragraphs: What fails, how often, why it matters]

## Symptoms
[What operator experiences when failing]

## Root Causes
[Why it fails - technical explanation]

## Prevention
[Maintenance that prevents or delays failure]

## Diagnosis
[How to confirm this failure vs. other issues]

## Repair Options
[How to fix, costs, difficulty]
```

### What Makes Good Failure Documentation

1. **Specific symptoms** - Not "doesn't work", but "encoder skips every 3rd step"
2. **Root cause explanation** - Why does it fail? (wear, oxidation, thermal stress)
3. **Prevention guidance** - Can maintenance prevent it? How effective?
4. **Repair options** - DIY possible? Parts cost? Professional cost?
5. **Community data** - How common? What's failure rate? Typical age at failure?

---

## Review Process

### What We Check

**Technical accuracy:**
- Procedures safe and correct?
- Time estimates realistic?
- Tools appropriate?
- Acceptance criteria clear?

**Completeness:**
- All sections filled in?
- Safety warnings present?
- Troubleshooting included?
- Links work?

**Style:**
- Follows template?
- Clear writing?
- Checkbox format used?
- Proper markdown formatting?

### Typical Turnaround

- **Pull requests:** Reviewed within 1 week
- **Issues:** Added within 2 weeks
- **Emails:** Added within 2 weeks

### Feedback

We may ask you to:
- Clarify a procedure step
- Add safety warnings
- Adjust time estimates
- Provide more detail

**Don't take it personally!** We want high-quality MRCs that keep operators safe and equipment working.

---

## Recognition

### Contributors List

All contributors added to `CONTRIBUTORS.md`:

```markdown
- **[Your Name/Callsign]** - [Equipment] MRCs
```

### Author Credit

Each MRC includes revision history:

```markdown
| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-15 | Initial release | [Your Callsign] |
```

### Top Contributors

README shows statistics:
- Most MRCs contributed
- Most equipment covered
- Most comprehensive documentation

---

## Governance

### Maintainers

Current maintainers:
- Mervyn Martin (W5EGO) - Founder

### Adding Maintainers

As repository grows, we'll add maintainers for:
- Specific equipment categories
- Regional support
- Language translations

**Interested in being a maintainer?**
- Contribute quality MRCs
- Participate in discussions
- Help review submissions
- Express interest (open issue or email)

### Decision Making

**Minor changes** (typos, formatting): Approved by any maintainer

**Major changes** (new structure, policy): Discussed in Issues, consensus required

**Disputes**: Founder (W5EGO) has final say

---

## Code of Conduct

### Be Respectful

- Welcome newcomers
- Assume good faith
- Be patient with questions
- No personal attacks
- No harassment

### Be Collaborative

- Share knowledge freely
- Give credit where due
- Help improve others' contributions
- Accept constructive feedback

### Be Accurate

- Test procedures before documenting
- Cite sources when possible
- Correct mistakes when found
- Don't guess - research or ask

### Be Safe

- Safety first, always
- Document hazards completely
- Don't encourage unsafe practices
- When in doubt, recommend professional help

---

## Questions?

**Open a GitHub Discussion:**
- Q&A section for questions
- Ideas section for suggestions
- Show and Tell for sharing results

**Email maintainer:**
- [email address]

**No question too basic!** We want this repository accessible to all skill levels.

---

## License

By contributing, you agree to license your contributions under [CC BY-SA 4.0](LICENSE).

**This means:**
- Your work will be freely shared
- Others can modify and build upon it
- You'll be credited
- Derivatives must use same license

---

## Getting Started Checklist

Ready to contribute? Follow this:

```
☐ Read this CONTRIBUTING.md (you're doing it!)
☐ Fork repository (or prepare other contribution method)
☐ Choose equipment you know well
☐ Research maintenance procedures (manuals, forums, experience)
☐ Copy template (MRC-template.md or failure-mode-template.md)
☐ Write your MRC (clear, detailed, safe)
☐ Test procedure yourself (if possible)
☐ Take photos (optional but encouraged)
☐ Submit contribution (PR, issue, or email)
☐ Respond to any feedback
☐ Celebrate! You've helped the community! 🎉
```

---

## Ideas for Contributions

**Not sure what to contribute? Here are needs:**

### High Priority Equipment

- ☐ Icom IC-705 (popular portable)
- ☐ Elecraft KX2/KX3 (QRP favorites)
- ☐ Xiegu X6100 (new popular SDR)
- ☐ Yaesu FT-991A (popular all-mode)
- ☐ Kenwood TS-590SG (popular HF)
- ☐ VHF/UHF mobiles (any manufacturer)
- ☐ Handheld transceivers (any manufacturer)

### High Priority Categories

- ☐ Amplifiers (maintenance procedures)
- ☐ Antenna systems (tower climbing safety, weatherproofing)
- ☐ Rotators (bearing maintenance, controller calibration)
- ☐ Power systems (battery maintenance, solar panel cleaning)
- ☐ Test equipment (calibration procedures)
- ☐ SDR equipment (cooling, calibration)

### Documentation Improvements

- ☐ Add photos to existing MRCs
- ☐ Create video tutorials
- ☐ Translate to other languages
- ☐ Create quick reference cards (printable)
- ☐ Improve Google Sheets templates

### Community Building

- ☐ Share this repository with your club
- ☐ Write blog post about using MRC system
- ☐ Present at club meeting
- ☐ Submit article to QST, CQ, or other magazine

---

**73 and thank you for contributing!**

**Together we keep the ham radio community's equipment running reliably.**

*"Failure points usually imply lack of maintenance." - W5EGO*
