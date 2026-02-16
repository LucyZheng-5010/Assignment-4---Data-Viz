# Assignment-4---Data-Viz
```js
function setup() {
  background(0)
  createCanvas(400, 400);
  // load json data and store in variable test
  test = loadJSON('https://api.exchangerate-api.com/v4/latest/USD')
}

function draw() {
  if (test === undefined) return;

  const rates = Object.values(test.rates);

  // only use first 10 
  for (let i = 0; i < 10; i++) {
    let x = i * 40;          
    let h = rates[i] * 0.3;    
    let y = 400 - h;       
// --- if ＞500 ---
    if (rates[i] > 500) {
      fill(46, 204, 113);
    } else {
      fill(100, 200, 255);
    }
    rect(x, y, 30, h);       
    fill(0);
    text(floor(rates[i]), x + 5, 390); 
  }

  noLoop();
}
```
I’m using the exchange-rate link. Because the gap between the largest and smallest values is so huge, I tried a lot of different ways to get everything to fit on the canvas. But in the end, the largest value still went past the top edge of the canvas.
