# <img src=".github/assets/logo.png" alt="EBB Logo" align="right" width="120px">Eagler Block Bounds Tool v1.0
 Simple tool for converting blockbench hitboxes to eaglercraft.<br>
 With bonus hitbox rotation code! _(Please credit if used)_


<img src=".github/assets/preview.png" alt="Preview"><br>

<hr>

 ## Versions
 __v1.0__ - Base source code

 <hr>

## Ussage
 1. Use java model inside of blockbench
 2. Create box around model for desired hitbox
 3. Copy the box's position and size and input into tool
 4. Copy exported eaglercraft code
 5. Use the code!

<hr>

## Hitbock Rotation Code

Replace values inside of `float[] bounds = {};` with output from tool.

```java
float[] bounds = {0.0F, 0.0F, 0.0F, 1.0F, 1.0F, 1.0F};

public void setBlockBoundsBasedOnState(IBlockAccess worldIn, BlockPos pos) {
    EnumFacing enumfacing = worldIn.getBlockState(pos).getValue(FACING);
    this.setBlockBounds(bounds[0], bounds[1], bounds[2], bounds[3], bounds[4], bounds[5]);
    if (enumfacing == EnumFacing.NORTH) {
        this.setBlockBounds(bounds[0], bounds[1], bounds[2], bounds[3], bounds[4], bounds[5]);
    } else if (enumfacing == EnumFacing.SOUTH) {
        this.setBlockBounds(1.0F - bounds[3], bounds[1], 1.0F - bounds[5], 1.0F - bounds[0], bounds[4], 1.0F - bounds[2]);
    } else if (enumfacing == EnumFacing.EAST) {
        this.setBlockBounds(1.0F - bounds[5], bounds[1], bounds[0], 1.0F - bounds[2], bounds[4], bounds[3]);
    } else if (enumfacing == EnumFacing.WEST) {
        this.setBlockBounds(bounds[2], bounds[1], 1.0F - bounds[3], bounds[5], bounds[4], 1.0F - bounds[0]);
    }
}
```

<hr>

>__Finally [here](https://eaglerblockbounds.web.app/) is the live version of the code!__