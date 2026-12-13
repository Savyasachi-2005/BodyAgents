# Original light theme (backup)

Untouched copies of the files changed by the dark "specimen lab" theme.
`.ts.bak` files are not compiled. To restore the original look:

    cp theme-backup/original/globals.css app/globals.css
    cp theme-backup/original/three/viewer.ts.bak   app/lib/three/viewer.ts
    cp theme-backup/original/three/hotspots.ts.bak app/lib/three/hotspots.ts

(Per-organ `accent` colors in `app/lib/anatomy-data.ts` were also brightened;
restore them with `git checkout master -- app/lib/anatomy-data.ts`.)
