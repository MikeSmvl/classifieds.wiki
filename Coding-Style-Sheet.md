## Our team follows several specific coding style:

**Variable Naming Style:** We're using the camelcase style, so whenever we declare a variable, the first letter of the word is always in lowercase and then any additional words would be chain to the previous word with a capital letter.

Ex: `var adPage = {}`

**Class Naming Style:** Similar to variable naming style, except that the first letter of the word is uppercase. Since we're using Vue js as the front-end frameword, those components will be end with _.vue_.

Ex: `UserProfile.vue`

**Folder Structure:** We're following the react way of grouping pages as a component, so the our folder structure looks something like this.

Ex: Component(Folder)  
                   |__UserProfile.vue  
                   |__AdPage.vue  
                   |__SignIn.vue  

**Trailing Spaces:** We're using eslint to track our coding style, it helps us structure code in a centralized format. For spaces in function calling, the function name must always be next to the parenthesis.

Ex: `function() {}` // Good!
    `function () {}` // Bad!

**Function calling:** We're using ES6 to call functions, we want to maximize our use for arrow functions in our codes.

Ex: `() => {}` // Ideal
    `function() => {}` // Less Ideal

**Importing Style:** We're using import instead of require for importing files to most of our files unless the library does not allow it.

Ex: `import ad from './ad'` // Ideal
    `var ad = require('./ad')` // Less Ideal