# SDAS Dashboard

A one-page dashboard for the [Software Development Agent Stack](https://github.com/tahirraufkeeyu/software-development-agent-stack) — browse and filter all 64 Claude skills across 8 departments.

## What's inside

- `index.html` — the entire app: Three.js shader background, GSAP animations, Tailwind via CDN, all 64 skills inlined.
- `skills.json` — source-of-truth skill metadata (name, description, safety, department).
- `vercel.json` — static deploy config with sane security headers.

No build step. Just static HTML.

## Local preview

```bash
python3 -m http.server 5173
# open http://localhost:5173
```

## Deploy

Push to GitHub, then import the repo on [vercel.com/new](https://vercel.com/new). No framework preset needed — it's pure static.

## Regenerate skill data

If the SDAS repo gets new skills, regenerate `skills.json` and re-inline:

```bash
# from the SDAS repo root
python3 - <<'PY' > /path/to/sdas-dashboard/skills.json
import os, json, re
data = []
for d in sorted(os.listdir('departments')):
    skd = f'departments/{d}/skills'
    if not os.path.isdir(skd): continue
    for s in sorted(os.listdir(skd)):
        p = f'{skd}/{s}/SKILL.md'
        if not os.path.isfile(p): continue
        m = re.search(r'^---\n(.*?)\n---', open(p).read(), re.DOTALL)
        meta = {k.strip():v.strip() for k,v in (l.split(':',1) for l in m.group(1).split('\n') if ':' in l)} if m else {}
        data.append({'department':d,'name':s,'description':meta.get('description',''),'safety':meta.get('safety','safe')})
print(json.dumps(data, indent=2))
PY
```

Then replace the `const SKILLS = [...]` array in `index.html` with the new JSON.

## License

MIT.
