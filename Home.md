Welcome to the Avalonia.Svg wiki!

# Known Issues
### 😷 Mask
- Mask elements could not perform very well for avalonia api's limitation.
For the svg below, mask in Avalonia.Svg will always produce a partially transparent for element that applied a mask which is with no opacity.
``` xml
<svg version="1.1"
    xmlns="http://www.w3.org/2000/svg"
    xmlns:xlink="http://www.w3.org/1999/xlink">
    <defs>
        <mask id="Mask">
            <circle cx="0" cy="0" r="100" fill="#888888"  />
            <g transform="translate(20,20)">
                <circle cx="100" cy="100" r="100" fill="#333333"  />
            </g>
        </mask>
    </defs>
    <rect x="0" y="0" width="200" height="200" fill="green" />
    <rect x="0" y="0" width="200" height="200" fill="red" mask="url(#Mask)" />
</svg>
```
The result of Avalonia.Svg:

<img src="https://user-images.githubusercontent.com/20198528/228322852-0c92745a-c07d-422d-9dbf-42807a7e4a4f.png" width="200px" height="200px"></img>

The result that should be:

<img src="https://user-images.githubusercontent.com/20198528/228323442-fb377c69-c43c-418b-b4a8-13153b6a2f30.svg" width="200px" height="200px"></img>



