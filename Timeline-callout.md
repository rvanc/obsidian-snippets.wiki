# Summary
The timeline snippet allows the use of obsidian callouts to make custom timelines. This is done via nested callouts.

Currently three types of timeline are available:
- Single timeline with events that can go left or right of the line.
- Single timeline with all events to the right of the timeline.
- A double with two timelines next to each other.

# Examples

Some examples on how to make the different types of timelines.

## Default timeline

A timeline entry, called event, exists out of three parts:
- Event title, which is the year or however you want to format the 'date' of your timeline event.
- Event heading, the title of the event. Markdown headings can be used for this.
- A description/ body for the event.

<img width="724" height="472" alt="image" src="https://github.com/user-attachments/assets/6e56eb9d-4ed7-4e42-a9c5-f8a54a8ce611" />

And here is how this timeline was made. Explanations are below the snippet.

```
> [!timeline]
> > [!event-right-slate] A year/ date marker
> > ### A heading
> >A description of what happened.
>
> > [!event-left-slate] In the year of the Lord, 1478
> > ### Raid on the ford
> > The unfinished bridge works are burned.
>
> > [!event-right-slate] 1540 IC
> > ### County chartered
> > Imperial charter establishes the Grafschaft.
```

The timeline is started by making a callout with `[!timeline]`. Events on the timeline are then added by nesting callouts within this timeline callout.
An event is started with a nested `event` callout. You can add `right` or `left` to the callout to choose which side of the line the event is rendered. You can also choose a color for the event, in this example the color is `slate`, a dark grey. The color is applied to the lozenge event marker on the line and the event date text of the event.

All the available colors:
- `gold` - a golden yellow
- `crimson` - a burgundy red
- `azure` - a dark blue
- `verdant` - a dark green
- `violet` - a nice purple
- `slate` - a dark grey

These colors can easily be changed, look in the css snippet for the name of these colors and change the hex value. Example for gold: `--timeline-color-gold`

## Single timeline

Works the same as the default timeline. All events are rendered to the right of the timeline so side doesn't need to be added to the event callouts.

<img width="720" height="427" alt="image" src="https://github.com/user-attachments/assets/74295aef-c1cb-4149-ba2d-c643a87995ea" />

Snippet:
```
> [!timeline-single]
> > [!event-gold] 850 IC
> > ### Founding of the city
> > The city is founded on the river banks.
>
> > [!event-verdant] 851 - 1139 IC
> > ### Life is good
> > A time of peace.
>
> > [!event-crimson] ☠️1140 IC
> > ### Sacking of the city
> > The enemy sacks the city, rendering it to cinders.
```

## Double timeline

This works by adding slots to the timeline events by adding the `sx` callout, where x is any number from 1 to 15 (could be expanded but I have no need for more at the moment).
This is still a single timeline, so you also have to add a `right` or `left` callout to each event slot, so it ends up in the correct timeline. 

<img width="754" height="846" alt="image" src="https://github.com/user-attachments/assets/649d0659-53b4-4dcd-bbd2-4bf0143ec44d" />

The snippet:
```
> [!timeline-columns]
> ### Timeline A
> ### Timeline B
>
> > [!event-left-s1-crimson] 1147
> > ### Attack!
> > The border provinces are attacked
>
> > [!event-left-s3-azure] 1149
> > ### Holding out.
> > Holding out for reinforcements.
>
> > [!event-left-s5-crimson] 1150
> > ### Victory!
> > The enemy is defeated!
>
> > [!event-right-s1-azure] 1147
> > ### Reports reach the capital
> > People are horrified!
>
> > [!event-right-s2-crimson] 1148
> > ### The muster
> > The Crown starts the muster and envoys are dispatched
>
> > [!event-right-s4-azure] 1150
> > ### Onwards!
> > The relief army heads for the borders.
```