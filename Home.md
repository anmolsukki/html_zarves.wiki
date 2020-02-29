```jsx
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Make a hover with content on a div</title>
  </head>
  <style>
    .card {
      position: relative;
      width: 200px;
      height: 200px;
      border: 1px solid blue;
      overflow: hidden;
    }

    .card > div {
      height: 100%;
      width: 100%;
    }

    .card .foreground {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      transform: translateY(100%);
      background-color: blue;
      transition: 0.5s ease;
    }

    .card:hover .foreground {
      transform: translateX(0);
    }
  </style>
  <body>
    <div class="card">
      <div class="foreground">Anmol</div>
    </div>
  </body>
</html>
```