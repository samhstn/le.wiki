### State
```javascript
{
  langdir: ende,
  words: [
    {en: hello, de: hallo},
    {en: goodbye, de: Auf Wiedersehen},...
  ],
  count: 1,
  showing: [true, true, false, false, false]
}
```

###### langdir: 
show the language direction

###### words:
an array of objects of all the words

###### count:
the current count of which word you are looking at

###### showing:
an array of which words are showing in the learning environment

### Redis

```javascript
allwords [{en: hello, de: hallo}, {en: goodbye, de: Auf Wiedersehen},...]
```