# CLAUDE.md - AI Assistant Guide for Creative Writers' Toolkit

**Last Updated**: November 16, 2025
**Repository**: Creative Writers' Toolkit
**Purpose**: AI-assisted creative writing system for stories, screenplays, and novels

---

## Project Overview

The Creative Writers' Toolkit is a Python-based system that uses OpenAI's GPT models to help writers develop creative works through a structured 5-stage workflow. This is **NOT an automated story generator** - it's a collaborative tool where AI generates raw material and writers shape it into polished work.

### Core Philosophy
- **Human creativity is essential** - Writers make all editorial decisions
- **Progressive refinement** - Each stage builds on edited output from previous stages
- **GIGO principle** - Quality depends on writer involvement at each step
- **Iterative improvement** - Scenes should be manually refined before script generation

---

## Architecture Overview

### Main Workflow (5 Sequential Stages)

```
1. Characters → 2. Synopsis → 3. Scene Breakdown → 4. Script → 5. Assembly
   (edit)         (edit)         (edit & refine)      (edit)     (final)
```

Each stage produces text files that serve as input for the next stage. Writers MUST edit between stages for quality output.

### Directory Structure

```
Creative-Writers-Toolkit/
├── Core Workflow Scripts
│   ├── 1Create some characters.py        # Character generation
│   ├── 2Create some synopses.py          # Story synopsis creation
│   ├── 3Break down synopsis or scene into list.py  # Scene breakdown
│   ├── 4Turn scene files into scripts.py # Screenplay formatting
│   └── 5Assemble scripted scenes into a script.py  # Final assembly
│
├── Support Tools
│   ├── character_conversation.py         # Test character voices
│   ├── character_conversation_novel.py   # Novel format conversations
│   ├── Utilities_Live_Character_Chat.py  # GUI character chat
│   ├── Utilities_renumber_scene_files.py # File management
│   ├── Utilities_story_structure.py      # Structure analysis
│   ├── Utilities_Split scene lists into scene files.py
│   └── scratchpad.py                     # Experimental sandbox
│
├── Configuration & Templates
│   └── planprompts/                      # 29 prompt templates
│       ├── prompt01.txt                  # Character creation template
│       ├── synopsisprompt.txt           # Synopsis generation
│       ├── scriptscene.txt              # Script formatting
│       └── [26 more templates]
│
├── Resource Libraries
│   ├── characters/                       # 50+ character templates
│   │   ├── alien species/
│   │   ├── cowboys/
│   │   ├── fantasy quest characters/
│   │   └── [more genres]
│   ├── synopses/                        # 14 story collections
│   ├── scenelists/                      # Example scene breakdowns
│   └── primers/                         # Inspiration materials
│
├── Examples
│   ├── full_script_the lost kitten.txt # Complete output example
│   ├── COLD_WAR_SCRIPT_BAD EXAMPLE.txt # Unedited AI output
│   └── cold war_script_better example using rewritten scene breakdowns.txt
│
└── Configuration
    └── openaiapikey.txt                 # OpenAI API key (required)
```

---

## Technical Stack

### Current State (NEEDS UPDATE)
- **Language**: Python 3.x
- **AI Model**: GPT-3 `text-davinci-002` (⚠️ DEPRECATED)
- **API**: OpenAI `Completion` API (⚠️ LEGACY)
- **Dependencies**:
  - `openai` library (legacy version)
  - `tkinter` (GUI file dialogs)
  - Standard library: `os`, `re`, `time`

### Critical Issues
⚠️ **The current codebase uses DEPRECATED OpenAI technology**:
- `text-davinci-002` model is being phased out
- Legacy `Completion` API will be discontinued
- Code will stop working without migration

### Required Updates
See "Immediate Action Items" section below.

---

## How Each Component Works

### 1. Character Creation (`1Create some characters.py`)
**Input**:
- Genre/story type (optional)
- Supporting files (synopses, other characters, inspiration)
- Character tweaks (relationship, role, etc.)

**Process**:
- Loads template from `/planprompts/prompt01.txt`
- Substitutes placeholders with user inputs
- Calls GPT-3 with temperature=1.0, max_tokens=1000
- Generates 7-section character profile

**Output** (2 files per character):
- Full character file: `[CharacterName]_[number].txt`
  - Personality (contradictions, conflicts)
  - Physical appearance & voice
  - Life history
  - Archetype
  - Quirks and flaws
  - Big 5 personality traits
- Precis file: `Precis_[CharacterName]_[number].txt`
  - One-paragraph summary

### 2. Synopsis Generation (`2Create some synopses.py`)
**Input**:
- Character files (from step 1 or existing)
- Additional inspiration (themes, settings, poetry, news, etc.)
- Story type/genre

**Process**:
- Uses `/planprompts/synopsisprompt.txt`
- Combines characters and inspiration materials
- Generates ~500-word, 6-paragraph synopsis

**Output**:
- Synopsis file: `[title]_synopsis.txt`

### 3. Scene Breakdown (`3Break down synopsis or scene into list.py`)
**Input**:
- Synopsis file (from step 2)
- OR existing scene file for further breakdown

**Process**:
- Uses `/planprompts/synopsistoscenelist.txt` or `synopsistoscenelist_multi.txt`
- Breaks story into numbered scenes (SCENE0001, SCENE0002, etc.)
- Can recursively break down individual scenes for more detail
- Interactive refinement loop

**Output**:
- Individual scene files: `SCENE0001.txt`, `SCENE0002.txt`, etc.
- Each contains: location, time, characters, action description

**⚠️ CRITICAL STEP**: Writers MUST manually edit scene files here. The example comparison shows:
- **Bad output**: Bland, generic scenes
- **Good output**: Detailed, specific, character-driven scenes with atmosphere

### 4. Script Conversion (`4Turn scene files into scripts.py`)
**Input**:
- Scene breakdown files (edited from step 3)
- Previous scene scripts (for continuity)

**Process**:
- Uses `/planprompts/scriptscene.txt`
- Applies Hollywood screenplay format:
  - INT./EXT. headers
  - Character names (centered, uppercase)
  - Dialogue formatting
  - Action lines
  - Parentheticals

**Output**:
- Script files: `SCRIPT_SCENE0001.txt`, etc.

### 5. Assembly (`5Assemble scripted scenes into a script.py`)
**Input**:
- Individual script scene files

**Process**:
- Concatenates scenes in order
- Maintains formatting

**Output**:
- Complete screenplay: `full_script_[title].txt`

---

## Prompt Template System

### Template Files Location
`/planprompts/*.txt`

### Placeholder Variables
Templates use `<<VARIABLE>>` placeholders that get replaced at runtime:

- `<<STORYTYPE>>` - Genre or story type
- `<<SUPPORTINGFILES>>` - Reference material content
- `<<TWEAK>>` - User customization/direction
- `<<SCRIPTEXAMPLE>>` - Example format reference
- `<<BACKGROUND>>` - Story context
- `<<NOTES>>` - Additional instructions
- `<<STORYSOFAR>>` - Previous scenes for continuity

### Example Template Structure
```
You are a creative writer developing a <<STORYTYPE>> story.

Based on the following material:
<<SUPPORTINGFILES>>

Create a character who <<TWEAK>>.

[Additional instructions...]
```

### Key Templates
- `prompt01.txt` - Character creation (7-section profile)
- `synopsisprompt.txt` - 6-paragraph synopsis generation
- `synopsistoscenelist.txt` - Synopsis to scene breakdown
- `scriptscene.txt` - Scene to screenplay formatting
- `characterchatprompt.txt` - Character dialogue testing
- `noveliseprompt.txt` - Novel format conversion
- `rewriteprompt.txt` - Scene refinement

---

## API Integration Details

### Current Implementation (Legacy)
```python
openai.api_key = open_file('openaiapikey.txt')

response = openai.Completion.create(
    engine='text-davinci-002',
    prompt=prompt,
    temperature=1.0,
    max_tokens=1000,
    top_p=1.0,
    frequency_penalty=0.5,
    presence_penalty=0.0,
    stop=['asdfasdf']
)
```

### Parameter Settings by Script
| Script | Engine | Temp | Tokens | Freq Penalty | Pres Penalty |
|--------|--------|------|--------|--------------|--------------|
| 1 (Characters) | text-davinci-002 | 1.0 | 1000 | 0.5 | 0.0 |
| 2 (Synopsis) | text-davinci-002 | 1.0 | 1000 | 0.5 | 0.0 |
| 3 (Scenes) | text-davinci-002 | 1.0 | 1500 | 0.5 | 0.0 |
| 4 (Scripts) | text-davinci-002 | 0.8 | 2000 | 0.5 | 0.0 |

### Error Handling
- Max 5 retries per API call
- 1-second delay between retries
- Returns `None` on failure after max retries
- No exponential backoff

---

## File Naming Conventions

### Characters
- Full: `[Name]_[number].txt` (e.g., `Damien_Drake_25.txt`)
- Precis: `Precis_[Name]_[number].txt`

### Scenes
- Four-digit zero-padded: `SCENE0001.txt`, `SCENE0002.txt`
- Scripts: `SCRIPT_SCENE0001.txt`

### Synopses
- Free-form with `_synopsis.txt` suffix

### Encoding
- All files use UTF-8 encoding for international character support

---

## What Works Well

✅ **Progressive Workflow**
- Breaking creative process into stages prevents AI overwhelm
- Clear boundaries between AI generation and human editing

✅ **Manual Editing Integration**
- System explicitly requires human intervention
- Example comparisons prove the value of editing

✅ **Template Flexibility**
- Easy to customize for different genres
- Placeholder system is simple but effective

✅ **Character Tools**
- Conversation utilities help test voice consistency
- Character libraries provide good starting points

✅ **Text File Format**
- Easy to edit in any editor
- Version control friendly
- No proprietary lock-in

---

## Known Issues & Limitations

### Critical Issues

❌ **Deprecated API (URGENT)**
- Current code uses `text-davinci-002` (being phased out)
- Uses legacy `Completion` API (will be discontinued)
- **Action Required**: Migrate to ChatCompletion API and GPT-4

❌ **Quality Without Editing is Poor**
- See `COLD_WAR_SCRIPT_BAD EXAMPLE.txt` - bland, generic output
- AI alone produces shallow characters and weak dialogue
- Requires significant writer involvement for quality

### Technical Debt

❌ **No Dependency Management**
- Missing `requirements.txt`
- No version pinning
- Unclear Python version requirement

❌ **Hardcoded Configuration**
- Settings embedded in each script
- No central config file
- Difficult to maintain consistency

❌ **Limited Error Handling**
- Basic retry logic only
- Poor error messages
- No graceful degradation

❌ **Setup Documentation**
- Assumes technical knowledge
- No installation guide
- No troubleshooting support

❌ **API Key Management**
- Stored in plain text file
- No environment variable support
- Security concerns

---

## Immediate Action Items

### 🔥 Priority 1: API Migration (CRITICAL)

**Problem**: Current code will stop working when OpenAI deprecates old API

**Solution**: Migrate to modern API

1. **Update OpenAI library**:
```bash
pip install openai>=1.0.0
```

2. **Replace Completion API with ChatCompletion**:
```python
# OLD (current):
response = openai.Completion.create(
    engine='text-davinci-002',
    prompt=prompt,
    ...
)

# NEW (required):
response = openai.ChatCompletion.create(
    model='gpt-4-turbo',
    messages=[
        {"role": "system", "content": "You are a creative writing assistant."},
        {"role": "user", "content": prompt}
    ],
    ...
)
```

3. **Update all 5 main scripts + utilities**

4. **Test thoroughly** with example workflows

5. **Adjust temperature/parameters** as needed for new models

### 🔧 Priority 2: Dependency Management

**Create `requirements.txt`**:
```txt
openai>=1.0.0
# tkinter is usually built-in with Python
```

**Document Python version**:
- Minimum: Python 3.7
- Recommended: Python 3.10+

**Add setup instructions to README**

### 📚 Priority 3: Configuration Management

**Create `config.yaml`**:
```yaml
openai:
  model: "gpt-4-turbo"
  api_key_file: "openaiapikey.txt"

parameters:
  character_creation:
    temperature: 1.0
    max_tokens: 1000
    frequency_penalty: 0.5

  synopsis:
    temperature: 1.0
    max_tokens: 1000

  script:
    temperature: 0.8
    max_tokens: 2000

directories:
  characters: "./characters/"
  synopses: "./synopses/"
  scenes: "./scenelists/"
  prompts: "./planprompts/"
```

---

## Future Enhancements

### Short-term (Next 3-6 months)
1. **Better Error Messages** - User-friendly error handling
2. **Progress Indicators** - Show API call progress
3. **Validation** - Check scene detail level before script conversion
4. **Backup System** - Auto-save before API calls
5. **Undo Functionality** - Revert to previous versions

### Medium-term (6-12 months)
1. **Web Interface** - Browser-based UI option
2. **Version Control** - Track iterations of scenes
3. **Comparison Tool** - Side-by-side version comparison
4. **Collaboration** - Multi-user project support
5. **Export Formats** - PDF, Final Draft, Fountain

### Long-term (12+ months)
1. **Quality Metrics** - Automated scene quality scoring
2. **Character Consistency** - Track character voice across scenes
3. **Structure Analysis** - Advanced story structure feedback
4. **Genre Libraries** - Expanded templates for TV, novels, games
5. **AI Model Selection** - Choose between multiple AI providers

---

## Best Practices for AI Assistants

### When Helping with This Project

1. **Understand the Philosophy**
   - This is collaborative, not automated
   - Writers must be involved at every stage
   - Quality requires human creativity

2. **Respect the Workflow**
   - Don't skip stages
   - Always recommend manual editing between stages
   - Reference the bad vs. good examples

3. **Know the Critical Path**
   - Stage 3 (Scene Breakdown) editing is MOST important
   - Script quality depends entirely on scene detail
   - GIGO principle applies throughout

4. **API Migration Priority**
   - Current code WILL break
   - Migration is urgent, not optional
   - Test thoroughly after migration

5. **Don't Over-Automate**
   - Resist adding full automation features
   - Preserve human decision points
   - Tools should assist, not replace

### Common User Requests

**"The output is bland"**
→ Check if they're editing scene breakdowns (step 3)
→ Show them the bad vs. good example comparison
→ Emphasize GIGO principle

**"API errors"**
→ Likely deprecated API issue
→ Recommend migration to GPT-4
→ Check API key validity

**"How do I install this?"**
→ Create requirements.txt first
→ Guide through API key setup
→ Recommend testing with character creation first

**"Can it write a complete novel automatically?"**
→ No - explain collaborative philosophy
→ Show 5-stage workflow
→ Emphasize required editing between stages

---

## Testing Guidance

### Manual Test Workflow

1. **Character Creation Test**
   ```
   Input: Genre "detective noir"
   Expected: 7-section character with noir tropes
   Verify: Both full and precis files created
   ```

2. **Synopsis Test**
   ```
   Input: 2 characters from step 1
   Expected: 6-paragraph, ~500-word synopsis
   Verify: Characters appear in story
   ```

3. **Scene Breakdown Test**
   ```
   Input: Synopsis from step 2
   Expected: 8-12 numbered scene files
   Verify: SCENE0001.txt format, proper numbering
   ```

4. **Manual Editing Check**
   ```
   Action: Edit SCENE0001.txt with more detail
   Verify: File saves correctly, content preserved
   ```

5. **Script Conversion Test**
   ```
   Input: Edited scene files
   Expected: SCRIPT_SCENE files with proper formatting
   Verify: INT./EXT., dialogue format, action lines
   ```

6. **Assembly Test**
   ```
   Input: Multiple SCRIPT_SCENE files
   Expected: Single complete screenplay
   Verify: Scenes in order, formatting maintained
   ```

### Automated Testing (To Be Implemented)
- Unit tests for each utility function
- Integration tests for workflow stages
- API mock tests (avoid actual API calls)
- File I/O tests
- Error handling tests

---

## Troubleshooting Guide

### Common Issues

**Problem**: `ModuleNotFoundError: No module named 'openai'`
**Solution**:
```bash
pip install openai
```

**Problem**: `FileNotFoundError: openaiapikey.txt`
**Solution**:
- Create file in project root
- Add OpenAI API key (no quotes, just the key)

**Problem**: API returns errors about deprecated model
**Solution**:
- Migrate to GPT-4 (see Priority 1 above)
- Update openai library: `pip install --upgrade openai`

**Problem**: Tkinter errors on Linux
**Solution**:
```bash
sudo apt-get install python3-tk
```

**Problem**: Scene files not found
**Solution**:
- Check working directory
- Verify file naming (SCENE0001 format)
- Check for extra spaces in filenames

**Problem**: Script output is low quality
**Solution**:
- Edit scene breakdown files (step 3) before script conversion
- Add specific details: setting, character actions, conflict
- See "better example" file for reference

---

## Resources

### Documentation
- **README.md** - Project overview and philosophy
- **YouTube Tutorials**:
  - https://www.youtube.com/watch?v=5M8bpU2bAAM
  - https://www.youtube.com/watch?v=L0CMp4geY-E
  - https://www.youtube.com/watch?v=RWuD5gic19c
- **Facebook Group**: https://www.facebook.com/groups/395627025698695/

### Examples to Study
- `full_script_the lost kitten.txt` - Complete successful output
- `COLD_WAR_SCRIPT_BAD EXAMPLE.txt` - Unedited AI output
- `cold war_script_better example using rewritten scene breakdowns.txt` - Edited output
- `/characters/` directory - Character template examples
- `/scenelists/cold war_BETTER EXAMPLE/` - Well-edited scene breakdowns

### External References
- OpenAI API Documentation: https://platform.openai.com/docs
- Screenplay formatting guide: https://www.scriptreaderpro.com/screenplay-format/
- Character development resources: Writing craft books

---

## Git Workflow

### Current Branch
- **Development**: `claude/add-project-documentation-01Gnhxf3AFiFT17CU8fQXpNF`
- **Main**: (not specified)

### Commit Guidelines
- Descriptive messages explaining changes
- Group related changes together
- Test before committing

### Recent History
```
04b21b6 Delete verbose directory
052d7d0 Add files via upload
167e0c3 Add files via upload
```

Note: History shows mostly file uploads, suggesting early development stage

---

## Project Status Summary

### ✅ What's Working
- Complete 5-stage workflow
- Character generation tools
- Template system
- Example library
- Utility tools

### ⚠️ What Needs Attention
- API migration (CRITICAL)
- Documentation
- Dependency management
- Error handling
- Configuration system

### 📊 Maturity Level
- **Concept**: Proven ✅
- **Functionality**: Working (but deprecated tech) ⚠️
- **Documentation**: Basic ⚠️
- **Production-Ready**: No ❌
- **Maintenance**: Needs update 🔧

### 🎯 Recommended Next Steps
1. Migrate to GPT-4 API (urgent)
2. Add requirements.txt
3. Create setup guide
4. Implement config file
5. Update examples with new API

---

## Contact & Community

### Reporting Issues
- Create GitHub issues for bugs
- Include error messages and steps to reproduce
- Specify Python and OpenAI library versions

### Contributing
- Follow existing code style
- Test changes thoroughly
- Update documentation
- Provide example outputs

### Community
- Facebook group for AI creative writing
- Share results and best practices
- Collaborate on prompts and templates

---

## License & Usage

*Check repository for license information*

### Ethical Considerations
- AI-generated content should be edited by humans
- Writers retain creative control and authorship
- Tool assists, doesn't replace human creativity
- Quality requires human judgment and taste

---

## Version History

**Current**: Initial CLAUDE.md creation (November 2025)
- Documented existing system
- Identified critical API migration need
- Outlined improvement roadmap

**Previous**: No formal versioning
- Git history shows incremental development
- Multiple file uploads and refinements
- Deletion of verbose/unnecessary files

---

## Glossary

**Precis**: One-paragraph character summary for quick reference

**Synopsis**: 6-paragraph, ~500-word story outline

**Scene Breakdown**: Detailed scene-by-scene outline with location, characters, action

**GIGO**: "Garbage In, Garbage Out" - quality depends on input quality

**INT./EXT.**: Interior/Exterior - screenplay location indicators

**Temperature**: AI randomness parameter (0=deterministic, 1=creative)

**Tokens**: Units of text processed by AI (roughly 4 chars = 1 token)

**Frequency Penalty**: Reduces repetition of words

**Presence Penalty**: Encourages topic diversity

---

**End of CLAUDE.md**

*This document should be updated as the project evolves, especially after API migration and major feature additions.*
