# Workflow

## Check the plot before commit to full rendering

It is frustrating to take a long time to render a full animation and find you are not quite happy with camera angle or range of your function. You can "preview" the animation using the following method: 
1. Setting `anime` to `False` will only render a image. Surface and contour plot is created while optimization process is disable. It is fast way to check if you are happy with configuration like camera angle or surface plot setting. 
2. Render your animation in low quality first.
3. Render with smaller surface resolution.
4. Render with fixed camera. 