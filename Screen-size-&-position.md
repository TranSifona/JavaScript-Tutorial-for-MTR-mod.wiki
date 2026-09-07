想看中文版？前往Bilibili-仙全铁，浏览各视频及专栏～

# 1. Screen size & position

One of the most popular applications of scripting for MTR mod is to mimic real-world LCD or LED screens on in-game vehicles. However, many people often stuck at moving it - If the screen isn't properly positioned, then you won't see it regardless of how many cool effects you add.

## Why is it so troublesome

For different vehicles, their model and appearance may differ significantly, so there're no simple built-in options to make your screen perfectly aligned to your vehicle.

If you already got your screen positioned at a good place, you may skip to the [next tutorial]().

## Basic code structure

There are plenty of ways to describe the size and position of screens. To make things easy, we will explain using the [Template Resource Pack](). It contains the basic code structure for controlling screen positioning.

> /* [SCREEN CONFIGURATIONS] */  
> let infoPanelConfig = {  
>
> "version": 1,  
> "texSize": [2000, 400],  
> "slots": [  
> {  
> "name": "info-panel",  
> "texArea": [0, 0, 2000, 400],  
>
> // "pos" controls the position of every vertex  
> "pos": [  
> [  
> [0.6595, 2.088, -0.4],  
> [0.7775, 2.02, -0.4],  
> [0.7775, 2.02, 0.4],  
> [0.6595, 2.088, 0.4]  
> ],  
> [  
> [-0.6595, 2.088, 0.4],  
> [-0.7775, 2.02, 0.4],  
> [-0.7775, 2.02, -0.4],  
> [-0.6595, 2.088, -0.4]  
> ]  
> ],  
>
> // "offsets" controls the transform distance of the screen  
> "offsets": [  
> [0.0, 0.0, 7.5],  
> [0.0, 0.0, 2.5],  
> [0.0, 0.0, -2.5],  
> [0.0, 0.0, -7.5]  
> ]  
> }  
> ]  
>
> };