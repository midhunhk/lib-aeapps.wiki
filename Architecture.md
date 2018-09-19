## Version 4.0

The cross dependencies of the current modules can be visualized using https://github.com/midhunhk/moon-shine, with the below code to be used in "data.js".

```
graphData = [
	{text: "core",_id: "node00", xPos: 752,yPos: 242 },
	{text: "contacts-api",_id: "node01", xPos: 334,yPos: 248 , links: [{"_id" : "node00"},{"_id" : "node03"},{"_id" : "node06"}] },
	{text: "database-helpers",_id: "node02", xPos: 1012,yPos: 195 , links: [{"_id" : "node00"}] },
	{text: "mocks",_id: "node03", xPos: 626,yPos: 150 , links: [{"_id" : "node00"}] },
	{text: "multi-contact",_id: "node04", xPos: 566,yPos: 283 , links: [{"_id" : "node00"},{"_id" : "node06"}] },
	{text: "runtime-permissions",_id: "node05", xPos: 1004,yPos: 321 , links: [{"_id" : "node00"},{"_id" : "node06"}] },
	{text: "utilities",_id: "node06", xPos: 643,yPos: 421 }
];
```