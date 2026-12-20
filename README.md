# NODE-01 Parametric 3D Enclosure (Python + CadQuery)

[![CAD](https://img.shields.io/badge/CAD-Python%20%2B%20CadQuery-7C3AED?style=flat-square)](./generate_enclosure.py)
[![Printer](https://img.shields.io/badge/Target%20Printer-Bambu%20Lab%20X2D-16A34A?style=flat-square)](#key-engineering-specs)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

Code-driven parametric 3D-printable enclosure for the **ZhiShao `NODE-01` landslide monitoring terminal**, supporting **Bambu Lab X2D** dual-nozzle multi-color and single-nozzle builds, complete with automated mesh verification, 2D engineering blueprints, and 3D renders.  
*使用 **Python + CadQuery** 参数化代码生成的“智哨防灾 `NODE-01`”滑坡监测终端 3D 打印外壳工程，支持拓竹 X2D 双喷嘴双色与单喷嘴单色打印，并附带自动化蓝图与 3D 渲染校验脚本。*

---

## Visual Preview / 渲染与蓝图预览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./output/node01_3d_preview.png" alt="NODE-01 Dual-Color 3D Render" width="100%" /><br />
      <sub><b>Dual-Color Edition (Glacier White + Cobalt Blue)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./output/node01_blueprint_2d.png" alt="NODE-01 2D Engineering Blueprint" width="100%" /><br />
      <sub><b>Automated 2D Engineering Blueprint</b></sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="./output/node01_singlecolor_preview_v2_2.png" alt="NODE-01 Single-Color Edition Preview" width="60%" /><br />
  <sub><b>Single-Color Single-Nozzle Edition Preview</b></sub>
</div>

---

## Key Engineering Specs / 关键结构参数

| Parameter | Specification |
| :--- | :--- |
| **Outer Dimensions** | `240.0 × 224.0 × 95.0 mm` (rotated `+90°` on build plate → `224 × 240 mm`) |
| **Target Build Volume** | Bambu Lab X2D dual-nozzle intersection (`235.5 × 256 × 256 mm`) |
| **Lid Interlock** | Dual-side North/South protruding tabs (`60 × 2.8 × 3.2 mm`) → matching through-slots (`60.8 × 3.6 mm`) |
| **Bottom Floor** | Smooth flat interior for flexible double-sided tape electronics layout |
| **Wall Cutouts** | West: power port (`24 × 18 mm`) · North: MicroSD slot (`22 × 10 mm`) · East: 2× sensor harness U-notches (`24 × 18 mm`) |
| **Top Lid Bezel Cutouts** | 1.8" `ST7735S` TFT module (`55 × 35 mm` PCB, `46 × 34.5 mm` bezel) + LED module (`Ø11.6 mm` hole, `20 × 20 mm` rim) |
| **Auto Print Orientation** | Bottom box rests flat at `Z = 0`; top lid flipped `180°` around X so cosmetic face lies flat at `Z = 0` |

---

## Quick Start / 重新生成模型与预览

```bash
pip install -r requirements.txt
python generate_enclosure.py       # Exports STL / 3MF / STEP into ./output/
python render_and_verify.py        # Verifies meshes & generates 2D blueprint + 3D preview
python render_singlecolor.py       # Generates single-nozzle preview render
```

> **Note on Fonts & Large `.step` Files**  
> Rendering scripts reference Windows CJK fonts (`simhei.ttf` / `msyh.ttc`); update those font paths if running on Linux/macOS.  
> Heavyweight editable CAD `.step` files (`11–14 MB` each) are excluded via `.gitignore` and can be published under **GitHub Releases** when needed.

---

## Output Deliverables / 交付清单

- `output/node01_box_bottom.stl` — Main base enclosure
- `output/node01_box_lid_main.stl` & `output/node01_box_lid_accent.stl` — Dual-nozzle lid parts
- `output/node01_box_lid_dualcolor.3mf` — Pre-aligned multi-color `.3mf` package
- `output/node01_box_lid_singlecolor.stl` — Single-nozzle lid
- `output/打印说明_拓竹X2D切片参数.txt` & `output/打印说明_拓竹X2D单喷嘴版.txt` — Bambu Lab X2D slicing notes

---

## Related Repositories

- [lqy-zzz/zhishao-node01-showcase](https://github.com/lqy-zzz/zhishao-node01-showcase) — Hardware BOM, architecture & real-board troubleshooting postmortem
- [lqy-zzz/esp32-embedded-verification-labs](https://github.com/lqy-zzz/esp32-embedded-verification-labs) — 12 ESP32-S3 hardware bring-up labs

---

## License

Released under the [MIT License](./LICENSE).