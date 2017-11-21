### **Welcome to the jQuery-Regex-Mask-Plugin wiki!**

This plugin provides ability to filter out keyboard inputs based on a custom regex expression. The plugin will normally allow all functional keyboard buttons to bypass the filtration, only character inputs (letters, digits, special symbols) will be checked against the regex filter.

**Sample usage:**

    `$(function() {`
        `$( "#accountNumber" ).regexmask("^[0-9]");`
    `});`
