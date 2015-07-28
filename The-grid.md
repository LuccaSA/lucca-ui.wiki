*Note: Don't want/need this component? Just add `@enable: false` to `{yourThemePath}/{yourTheme}/definitions/grid.overrides.less`.*

The grid shipped with Lucca-UI is a fully customisable responsive procedural grid. It defaults to a fluid 100% width (once substracted its 3em side margins) 12 columns grid.

#### Break-points

The grid has 4 different customisable break-points:
- `mobile`: screens less than 768px wide
- `tablet`: screens larger than mobile but smaller than 992px
- `desktop`: screens under 1200px width
- `large`: screens over 1200px

#### Spaced or not?

By default, the grid has no gutter (!) but it can be given to a specific column (`.lui.col` element) or all the columns in a given container (`.lui.container`) with the `spaced` css class.