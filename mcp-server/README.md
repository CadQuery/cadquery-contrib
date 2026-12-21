# CadQuery MCP Server

An [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server that
lets AI assistants execute CadQuery scripts and render, inspect, and export 3D
CAD models. Run it with the `cadquery-mcp` entry point.

For command-line workflows, use the existing
[cq-cli](https://github.com/CadQuery/cq-cli) project.

## Features

- **render** - Execute CadQuery code and produce shaded PNGs or SVG line drawings
  - Offscreen PNG rendering preserves assembly colors and part locations
  - Wires and edges render as lines alongside shaded parts
  - Multiple camera angles: isometric, isometric_back, front, back, top, bottom, left, right
  - Multi-view mode (isometric, front, top, right) for complex models
  - Configurable image dimensions
  - Hidden line rendering for SVG

- **inspect** - Get geometry information about a shape
  - Bounding box dimensions
  - Volume and surface area
  - Center of mass
  - Topology counts (solids, faces, edges, vertices)

- **get_parameters** - Extract customizable parameters from CadQuery scripts

- **export** - Export models to various formats
  - STEP, STL, SVG, DXF, AMF, 3MF, VRML, BREP
  - Assembly STEP exports retain names, colors, and locations

Shapes, Workplanes with multiple objects, nested assemblies, and multiple
`show_object()` outputs are supported. Failed MCP tool calls set `isError: true`.
All tool schemas reject unrecognized arguments. Empty models return CAD errors.
Python script output from `print()` is sent to the server's stderr.

## Installation

### Prerequisites

Use a dedicated environment with CadQuery 2.8 or later and MCP Python SDK 1.30 or
later (both below their next major version). Create and activate the environment
with conda:

```bash
conda create -n cadquery -c conda-forge cadquery=2.8.0 pip
conda activate cadquery
```

Or create it with mamba, then activate it in your conda-enabled shell:

```bash
mamba create -n cadquery -c conda-forge cadquery=2.8.0 pip
conda activate cadquery
```

PNG rendering requires a working VTK/OpenGL graphics backend, even when rendering
offscreen. If PNG rendering fails in your environment, request
`image_format: "svg"` for a line drawing that does not require a display.
The server reports PNG failures as errors and does not automatically switch formats.

### Install from Source

```bash
git clone https://github.com/CadQuery/cadquery-contrib.git
cd cadquery-contrib/mcp-server
python -m pip install .
```

For development (editable install):

```bash
python -m pip install -e .
```

### Run Tests

```bash
python -m pip install pytest
python -m pytest test_cadquery_mcp_server.py test_mcp_assemblies.py -v
```

## MCP Server Configuration

### Claude Code

Register the server from your CAD project's root, using absolute paths to the
Python interpreter with CadQuery/MCP installed and to this checkout's server:

```bash
claude mcp add --transport stdio --scope project cadquery -- \
  /absolute/path/to/environment/bin/python -u \
  /absolute/path/to/cadquery-contrib/mcp-server/cadquery_mcp_server.py
```

This writes a project-root `.mcp.json` (not `~/.claude/settings.json`):

```json
{
    "mcpServers": {
        "cadquery": {
            "type": "stdio",
            "command": "/absolute/path/to/environment/bin/python",
            "args": ["-u", "/absolute/path/to/cadquery-contrib/mcp-server/cadquery_mcp_server.py"]
        }
    }
}
```

Start or restart Claude Code in that project, approve the project server when
prompted, and check `/mcp`. `claude mcp get cadquery` shows the selected launcher,
scope, and status. A pending-approval status requires that interactive approval.
Use `--scope user` instead of `--scope project` for all projects. Local entries
take precedence over project entries, which take precedence over user entries;
remove stale registrations that shadow the intended checkout.

On WSL, run Claude Code and this Linux launcher inside WSL. A Windows-native
Claude Desktop process needs a Windows launcher or a `wsl.exe` wrapper instead.
If the Linux font cache is unwritable, add an `env` entry such as
`"XDG_CACHE_HOME": "/tmp/cadquery-cache"` to the server configuration.
See [Claude Code's MCP documentation](https://code.claude.com/docs/en/mcp).

### Claude Desktop

Add to your Claude Desktop configuration (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
    "mcpServers": {
        "cadquery": {
            "command": "cadquery-mcp"
        }
    }
}
```

**Note:** If using conda/mamba, you may need to specify the full path:

```json
{
    "mcpServers": {
        "cadquery": {
            "command": "/path/to/conda/envs/yourenv/bin/cadquery-mcp"
        }
    }
}
```

## MCP Usage Examples

Once configured, you can ask Claude to create 3D models:

> "Create a box with a hole through it"

Claude will execute:

```python
import cadquery as cq

result = (
    cq.Workplane('XY')
    .box(20, 20, 10)
    .faces('>Z')
    .workplane()
    .hole(5)
)
```

The `render` tool returns a PNG image to the MCP client. Image display and
saving depend on the client. To request an SVG line drawing, set `image_format`
to `svg`; SVG shows geometry outlines without part colors.

For example, pass these arguments to the `render` tool:

```json
{
    "code": "import cadquery as cq\nresult = cq.Workplane('XY').box(10, 20, 30)",
    "image_format": "png",
    "view": "isometric",
    "width": 800,
    "height": 600
}
```

PNG output is available through `render`. The `export` tool writes CAD files
and SVG drawings; it does not support PNG.

### Multi-View Rendering

For complex models, request multiple views:

> "Show me this bracket from multiple angles"

The server will return isometric, front, top, and right views.

### Parametric Models

CadQuery scripts can define parameters:

```python
height = 10.0  # Height of the box
width = 20.0   # Width of the box
depth = 5.0    # Depth of the box

import cadquery as cq
result = cq.Workplane('XY').box(width, height, depth)
```

Use the `get_parameters` tool to extract these for modification.

### Exporting Models

Export to STEP for manufacturing or STL for 3D printing:

> "Export this model as a STEP file to ~/models/bracket.step"

### Check a feature before exporting

Changing the spacing of two holes can leave the bounding box, volume and face
count in `inspect` unchanged. For this plate the drawing calls for 40.00 ± 0.05 mm
between centers. Measure the circular edges on the finished top face so the
check also catches a mistake in the placement code.

```python
import cadquery as cq

pitch = 40.08
result = (
    cq.Workplane("XY")
    .box(60, 40, 6)
    .faces(">Z").workplane()
    .pushPoints([(-pitch / 2, 0), (pitch / 2, 0)])
    .hole(5)
)

rims = result.faces(">Z").edges("%Circle").vals()
if len(rims) != 2:
    raise ValueError("Expected two circular edges on top")
spacing = (rims[0].arcCenter() - rims[1].arcCenter()).Length
if abs(spacing - 40.0) > 0.05:
    raise ValueError(f"Hole spacing {spacing:.2f} mm is outside tolerance")
```

Pass the script as `code` to `export` with a fresh `filename` ending in `.stl`.
The first call returns `isError: true` and writes no STL. Change only `pitch` to
`40.0` and retry. Check the call result before using the file, since a failed
export can leave a previous file in place.

This check runs on the CAD shape. For an optional check of the triangles
written to disk, see the [STL readback example](https://github.com/alphadl/mesh-repair-mcp/tree/main/examples/cadquery)
using the same plate and a second local MCP server.

## API Reference (MCP tools)

### render

Execute CadQuery code and return rendered image(s).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| code | string | required | CadQuery Python code to execute |
| image_format | string | "png" | Shaded PNG with colors, or SVG line drawing |
| view | string | "isometric" | Camera angle (isometric, isometric_back, front, back, top, bottom, left, right) |
| multi_view | boolean | false | Return multiple views |
| width | integer | 800 | Image width in pixels |
| height | integer | 600 | Image height in pixels |
| show_hidden | boolean | true | Show hidden lines in SVG; unused for PNG |

Image width and height must be integers from 16 through 4096. PNG rendering uses
VTK's offscreen OpenGL backend; a working graphics backend is required. Explicit
SVG rendering does not require a display. PNG failures are returned as errors,
rather than silently falling back to SVG.

### inspect

Get geometry information about the resulting shape.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| code | string | required | CadQuery Python code to execute |

### get_parameters

Extract customizable parameters from a script.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| code | string | required | CadQuery Python code to parse |

### export

Export the model to a file. `~` expands to the server user's home directory;
relative paths are interpreted from the server's working directory. Successful
exports report the absolute destination path. Parent directories must exist.
If the destination is a symlink, a successful export replaces the link and leaves
its target unchanged. Supply `format` when the filename has no extension.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| code | string | required | CadQuery Python code to execute |
| filename | string | required | Output filename |
| format | string | auto | Export format (STEP, STL, SVG, DXF, AMF, 3MF, VRML, BREP) |

## Writing CadQuery Scripts for MCP

Scripts should either:

1. Assign the final shape to a variable named `result`:
   ```python
   result = cq.Workplane('XY').box(1, 2, 3)
   ```

2. Use `show_object()` to output shapes:
   ```python
   box = cq.Workplane('XY').box(1, 2, 3)
   show_object(box)
   ```

`show_object(shape, name="mounting_plate")` preserves the supplied name in STEP
exports. Unnamed outputs use `object_0`, `object_1`, and so on. Duplicate names
receive numeric suffixes such as `_2`, while preserving other supplied names.

`show_object()` accepts CQ-editor-style display options. `color` accepts RGB or
RGBA tuples, color names, and `cq.Color` objects. The first RGB component sets
the scale: integers use 0–255; floats use 0–1. In byte RGB tuples, an integer
fourth component also uses 0–255 (128 is approximately half opaque); a float
fourth component uses 0–1. In normalized RGB tuples, the fourth component uses
0–1, including integer 0 and 1.

`alpha` is opacity from 0 (fully transparent) to 1 (fully opaque), matching
current CQ-editor, and overrides opacity embedded in `color`. The `rgba` option
accepts `(r, g, b, opacity)` and overrides both `color` and `alpha`. Its RGB values
follow the same scaling rule, but its opacity always uses 0–1. For example:

```python
show_object(result, options={"color": (64, 164, 223), "alpha": 0.75})
```

Assemblies may be assigned to `result` or passed to `show_object()`. Multiple
displayed objects are collected into an assembly, including display colors:

```python
import cadquery as cq
result = cq.Assembly(name="example")
result.add(cq.Workplane("XY").box(10, 10, 10), name="red_block",
           color=cq.Color("red"))
result.add(cq.Workplane("XY").box(5, 5, 5), name="blue_block",
           loc=cq.Location((20, 0, 0)), color=cq.Color("blue"))
```

## License

Apache License 2.0 - see [LICENSE](../LICENSE) for details.

## Contributing

Contributions are welcome! Please see the [cadquery-contrib](https://github.com/CadQuery/cadquery-contrib) repository for guidelines.
