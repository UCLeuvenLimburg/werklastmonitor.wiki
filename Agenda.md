## Events
Dit zijn alle mogelijke properties van een event:

Each event shown on the calendar can have the following properties. `id` and `startDate` are required, and `title` is strongly recommended.

* `id` - A unique identifier for the event. This is required and must be unique.
* `startDate` - The date the event starts on the calendar. This must be either passed as a JavaScript date object, or as a string following an ISO-like form of "yyyy-mm-dd HH:MM:SS" (time is optional, and within time, minutes and seconds are both optional).
* `endDate` - The date the event ends on the calendar. Defaults to the same date as `startDate`. This must be either passed as a JavaScript date object, or as a string following an ISO-like form of "yyyy-mm-dd HH:MM:SS" (time is optional, and within time, minutes and seconds are both optional).
* `title` - The name of the event shown on the calendar. Defaults to "Untitled".
* `url` - The URL associated with the event. The component has no built-in action associated with this, but it does add a "hasUrl" class to the event. To "follow" the URL, you'll need to listen for the `click-event` event and take the appropriate action.
* `classes` - A String with any additional CSS classes you wish to assign to the event.
* `style` - A String with any additional CSS styles you wish to apply to the event.