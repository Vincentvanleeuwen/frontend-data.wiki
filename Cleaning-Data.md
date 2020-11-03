Since I hadn't finished cleaning all the data yet I still needed to figure out a way to do this.
While scrolling through my merged data, I noticed around 15 entries that weren't correctly merged.

While going through the merged data, I've found multiple entries in the location column that didn't exactly show what I wanted it to show. Therefore I made a list of these incorrect entries, and created a function to fix or filter these entries.
These are all the incorrect entries:
- Almere Buiten → Almere
- Almere Stad → Almere
- Garage Maasburg → Maasburg
- Ziekenhuis) (Rotterdam → Rotterdam
- Heerhugowaard Centrum → Heerhugowaard
- Garage Oostwal-Oost → Oss
- Parkeergarage Emmawijk - Dek → Zwolle
- utrecht → Utrecht
- Garage Boschplein → Sneek
- haarlem → Haarlem
- Parkeergarage Station → DELETE

I started by looking around for a fix to make cities start with a capital letter. I found a great example on stack overflow that I could use.

```jsx
function capitalizeFirstLetter(string) {
  return string.charAt(0).toUpperCase() + string.slice(1);
}

console.log(capitalizeFirstLetter('foo')); // Foo
```
source: https://stackoverflow.com/questions/1026069/how-do-i-make-the-first-letter-of-a-string-uppercase-in-javascript

This piece of code checks the first letter in a string, and capitalizes it. 