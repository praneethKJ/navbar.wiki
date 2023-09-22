# Tailwind CSS Documentation for desktop first approach Configuration

## Configuration Import this in tailwind.config.js file

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    screens: {
      '2xl': {'max': '1535px'},
      'xl': {'max': '1279px'},
      'lg': {'max': '1023px'},
      'md': {'max': '767px'},
      'sm': {'max': '639px'},
    },
    container: {
      center: true,
      padding: '2rem',
    },
  },
  plugins: [],
}
```
##include this in you css file, for me its index.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
    .container {
        @apply max-w-[1535px] xl:max-w-[1279px] lg:max-w-[1023px] md:max-w-[767px] sm:max-w-[639px];
    }
}

@layer components {}
@layer utilities {}
```

## Navbar Component using above Configuration for tailwind to desktop first approach

### Usage

1. Import the `Navbar` component.
2. Include the `<Navbar />` component in your application where you want to display the navbar.

```javascript
import React from 'react';
import { useState } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faBars, faX } from '@fortawesome/free-solid-svg-icons';

function Navbar() {
    const [isNavOpen, setIsNavOpen] = useState(false);

    const onToggle = () => {
        setIsNavOpen(!isNavOpen);
    };

    return (
        <header className="bg-black">
            <nav className="flex justify-between items-center h-16 sticky text-white">
                <div className="logo text-xl mx-4"><a href="/">NewsToday</a></div>
                <div className="menu hidden md:block"><FontAwesomeIcon icon={faBars} onClick={onToggle} className="cursor-pointer mx-4 "/></div>
                <div className={`md:absolute md:bg-black md:min-h-[60vh] min-h-fit left:0 md:w-full md:z-[-1] md:flex md:items-center ${isNavOpen ?'top-[9%]':'top-[-400px]'}`}>
                    <ul className="flex mx-6 md:flex-col md:m-auto md:space-y-8">
                        <li className="mr-10 md:mr-0"><a className="hover:text-red-500 active:text-gray-400 " href="">Home</a></li>
                        <li className="mr-10 md:mr-0"><a className="hover:text-red-500 active:text-gray-400" href="/">About</a></li>
                        <li className="mr-10 md:mr-0"><a className="hover:text-red-500 active:text-gray-400" href="/">Contact</a></li>
                    </ul>
                </div>
            </nav>
        </header>
    )
}

export default Navbar;