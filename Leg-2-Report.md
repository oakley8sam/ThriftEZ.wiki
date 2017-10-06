So far, the only package we think we're going to need is Realm. Our basic plan is to use Realm for inter-session budget storage as well as our runtime data structuring. This avoids the need for playing with Java data structures too much, and lets us focus more on functionality. The wireframes below show the most important views (in our opinion) of the app.
[[images/MainActivity.png]] [[images/RecordActivity.png]] [[images/ViewEditActivity.png]]

Since we're not planning on using a lot of outside services (just Realm, at least at the minute), our structure is pretty straightforward. For purposes of elaboration, I included some of our internal structure in the diagram as well:
[[images/StructureDiagram.png]]

For this week, in anticipation of Leg 3, we've decided that our minimum viable product is an app which allows us to:

- Add a budget category
- Charge a budget category
- View the current balance of all budget categories
- Save data persistently across app sessions