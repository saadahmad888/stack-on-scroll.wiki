
# Stack-on-scroll

Stack-on-scroll is a lightweight and customizable JavaScript library that creates visually engaging stacking effects as users scroll down a page. It's ideal for interactive storytelling and dynamic layouts.

## Features

- Easy to use with minimal setup.
- Highly customizable (speed, effects, offsets).
- Lightweight, no dependencies.
- Works with any HTML structure.

## Installation

To install via NPM:

```bash
npm install stack-on-scroll
```

Alternatively, use Yarn:

```bash
yarn add stack-on-scroll
```

## Quick Start

### Import and Initialize

```javascript
import { Card, Outer } from 'stack-on-scroll';

function App() {
  return (
    <Outer>
      <Card index={1}>Your content here</Card>
      <Card index={2}>Your content here</Card>
      <Card index={3}>Your content here</Card>
    </Outer>
  );
}
export default App;
```

## 📺 Demo

Check out the Stack-on-scroll in action:

[View Demo Site](https://stack-on-scroll.vercel.app/).

![Stack on Scroll Demo](https://s11.gifyu.com/images/SyEJH.gif)

## Configuration Options

- `index`: Add index number on "Card" Component.

Example:

```javascript
import { Card, Outer } from 'stack-on-scroll';

function App() {
  return (
    <Outer>
      <Card index={1}>Your content here</Card>
      <Card index={2}>Your content here</Card>
      <Card index={3}>Your content here</Card>
    </Outer>
  );
}
export default App;
```

## Development

1. Clone the repo:

```bash
git clone https://github.com/saadahmad888/stack-on-scroll.git
```

2. Install dependencies:

```bash
npm install
```

3. Run the development server:

```bash
npm start
```

4. Build the project:

```bash
npm run build
```

## License

MIT License. See the LICENSE file for more details.

## Support

If you like Stack-on-scroll, please ⭐️ the repo!

For more unique and modern components visit **[Saad Ahmad](https://isaadahmad.com)**

---