# Navbar Component

This is a React component for a navbar, which displays a logo, menu icon, and a dropdown menu on small screens.

## Usage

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
            <nav className="flex justify-between text-white h-14 items-center relative z-10">
                <div className="logo text-2xl mx-4"><a href="/">NewsToday</a></div>
                <div className="menu md:hidden"><FontAwesomeIcon onClick={onToggle} icon={!isNavOpen? faBars: faX} className="cursor-pointer mx-4 text-lg" /></div>
                <div className={`md:static absolute z-[-1] bg-black md:min-h-fit min-h-[50vh] left-0 md:w-auto w-full flex items-center transition-all duration-500 ease-in ${isNavOpen ? 'top-[9%] opacity-100' : 'top-[-490px]'}`}>
                    <ul className="md:flex md:flex-row flex-row m-auto space-y-8 md:space-y-0">
                        <li className="menuItems md:mr-10"><a className="hover:text-red-500 active:text-gray-400 " href="">Home</a></li>
                        <li className="menuItems md:mr-10"><a className="hover:text-red-500 active:text-gray-400" href="/">About</a></li>
                        <li className="menuItems md:mr-10"><a className="hover:text-red-500 active:text-gray-400" href="/">Contact</a></li>
                    </ul>
                </div>
            </nav>
        </header>
    )
}

export default Navbar;