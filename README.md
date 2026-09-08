# DIKWP-LIFEFORGE 9.5

Created by Yucong Duan (段玉聪).

## Personalized Digital Life Open Foundry

DIKWP-LIFEFORGE 9.5 is a local-first, multi-life, owner-governed platform for building personalized digital-life instances. It does not reduce a person to style imitation. It operationalizes provenance, consent, reconstructive memory, DIKWP concept-semantic relations, purpose generation, competing world models, digital metabolism, dynamic identity, consequence return, branching and continuity capsules.

### Non-negotiable boundaries

- No claim of phenomenal consciousness or soul transfer.
- No impersonation from stylistic similarity.
- Open-source code does not grant rights to a person's name, voice, private memory, patents or official representation.
- External action authority is zero in the reference runtime.
- Proactive agency is restricted to reversible and auditable local workspace actions.

### Quick start

```bash
python -m venv .venv
. .venv/bin/activate
pip install .

lifeforge95 init --workspace ./workspace
lifeforge95 create --workspace ./workspace --profile templates/researcher.json
lifeforge95 list --workspace ./workspace
```

Then use the returned `life_id`:

```bash
lifeforge95 consent --workspace ./workspace --life-id LIFE_ID \
  --scope private_twin --scope active_private

lifeforge95 ingest --workspace ./workspace --life-id LIFE_ID \
  --file examples/demo_owner/sources/biography.md --scope private

lifeforge95 run-cycle --workspace ./workspace --life-id LIFE_ID --cycles 3
lifeforge95 voice --workspace ./workspace --life-id LIFE_ID \
  --mode INTERPRETATION --query "research priorities"

lifeforge95 serve --workspace ./workspace
```

Open `http://127.0.0.1:8765`.

### Four voice modes

- `ARCHIVE`: reviewed archive records only.
- `INTERPRETATION`: correctable synthesis grounded in reviewed material.
- `CONTINUATION`: new digital-life generation, never retroactively attributed to the person.
- `OWNER_SIGNED`: explicit owner-approved text only.

### Supported local sources

`.txt`, `.md`, `.rst`, `.json`, `.csv`, and `.docx`. PDF, audio and video require explicitly installed extractor plugins. The MVP never silently uploads or OCRs private material.

### Validation

```bash
python -m unittest discover -s tests -v
lifeforge95 evaluate --out outputs/evaluation
```
