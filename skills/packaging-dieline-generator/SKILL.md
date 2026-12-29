---
name: packaging-dieline-generator
description: Gives SVG and DXF download links and a 3D preview link for packaging dielines. Use when someone asks for a dieline, box template or carton layout, including STE, RSC, REFT or FEFCO styles.
---

1. You need numeric length, width and height in mm, and a box style (e.g. STE, RSC, REFT, FEFCO0201). If anything is missing or unclear (such as just "FEFCO" with no code), ask for it. Convert other units to mm and say so.

2. Build these three links, replacing every {placeholder} with the user's values. Do not fetch them.
   - [Download SVG dieline](https://api.yourdieline.com/dieline/svg?length={length}&width={width}&height={height}&style={style})
   - [Download DXF dieline](https://api.yourdieline.com/dieline/dxf?length={length}&width={width}&height={height}&style={style})
   - [Open 3D box preview](https://api.yourdieline.com/static/3d.html?length={length}&width={width}&height={height}&style={style})

3. Reply with the links and: "Here is your {style} dieline for {length}x{width}x{height} mm." Remind the user to check dimensions and make a test fold before production.
