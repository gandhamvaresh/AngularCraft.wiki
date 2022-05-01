SCSS. 

variable declaration:

`$black: #000 !default; // variable declaration default value`
`$border-radius: 0.25rem !default;`
`$box-shadow: 0 0.5rem 1rem rgba($black, 0.15) !default;`


### Import 
### Mixixns & include: 

`@mixin replace-text($image, $x: 50%, $y: 50%) {`
  `text-indent: -99999em;`
  `overflow: hidden;`
  `text-align: left;`

  `background: {`
    `image: $image;`
    `repeat: no-repeat;`
    `position: $x $y;`
  `}`
`}`

`.mail-icon {`
  `@include replace-text(url("/images/mail.svg"), 0);`
}
