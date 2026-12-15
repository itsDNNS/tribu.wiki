# Tasks and Responsibilities

Use tasks for shared household responsibilities, routines, and one-off to-dos. Tasks live under **Lists → Tasks**.

## What tasks support

- title, notes, due date (with or without a time), priority, and assignee
- recurring tasks: daily, weekly, every 2 weeks, monthly, the first weekday of the month (for example **First Monday monthly**), and yearly
- weekly duties: a weekly schedule with a default person per weekday, changes for single dates, and tasks created for the coming week
- groups by due date
- swipe, postpone, and undo
- reward stars for finishing a task, when [Rewards](Rewards) is in use
- reminders and notification buttons
- optional phone sync through CalDAV VTODO

## The task list

Open tasks are grouped by when they are due: **Overdue**, **Today**, **Upcoming**, and **No date**, followed by **Done**. When there are more than three overdue tasks, that group starts folded, and so does **Done**.

Each row shows the title, the due date, a repeat icon for recurring tasks, and a flag for high priority only. Overdue tasks show their date in the overdue colour.

Use the person chips at the top to see one person's tasks. Turn on **High priority only** to show just the high-priority tasks in each due date group and in **Done**. Use either filter on its own or both together. Turning the priority filter off shows all priorities again for the same person.

## Create and edit

- Select **New task**, or use **+**. See [Quick Capture and Activity](Quick-Capture-and-Activity) for the one-line field, for example `Water the plants every Sunday`.
- Tap a task to edit it.
- In a recurring task, **Recurrence** offers **Daily**, **Weekly**, **Every 2 weeks**, **Monthly**, the first weekday of the month, and **Yearly**.

## Weekly duties

Weekly duties are for a schedule that repeats every week but changes now and then, for example "Pick up the kids" at 15:30: one parent on Monday and Tuesday, the other Wednesday to Friday. Open them with **Weekly duties** at the top of the task list.

- **Set up a duty**: select **New duty**, enter what needs doing, a time (leave it empty for the whole day), and tick the weekdays with the person who usually does it.
- **A different time on some days**: each ticked day shows its usual time; tap it to give that day a time of its own, for example pickup at 12:00 on Wednesdays. Clear it to go back to the usual time.
- **Take turns every other week**: tick it to give each weekday a person for **Week A** and one for **Week B**, and say whether this week is week A or B. Weeks change on Monday.
- **Change a single date**: in the week view, tap the date and choose someone else, **Skip this date**, or **Back to the usual person**. This works up to two years ahead and never changes the weekly schedule; a one-off change does not carry over to the next week. Changed dates are marked **Changed**, skipped ones **Skipped**.
- **Pause a duty**: use the pause button next to a duty to pause it from one date to another, for example during school holidays. No tasks are created in that time and paused dates read **Paused** in the week. A person set for a single date still does it. Pauses show under the duty with their dates; tap one to end it (**Undo** brings it back).
- **Tasks**: Tribu creates the tasks for the coming seven days, already assigned to the person for that date, so they show up on Today, in reminders, on shared displays, and in phone sync. They are marked **Weekly duty** in the task list.
- Reassigning or deleting one of those tasks directly counts as a change for that date only.
- Changing a duty updates its open tasks of the coming days: a new title keeps a task someone moved by hand where it is, a new time applies to all open dates. Done tasks never change. Deleting a duty removes its open tasks from today on.
- Children see weekly duties but cannot change them. A member who leaves the family drops out of the schedule.

On Sunday evening, every grown-up with duties in the coming week gets a heads-up with how many are theirs; with none, there is no message. See [Notifications and Push](Notifications-and-Push#push-categories).

## Finish, postpone, or delete

- **Finish**: tick the circle, or swipe the row to the right on a touch screen.
- **Postpone**: swipe the row to the left, or use the more button, then choose **This evening**, **Tomorrow**, or **Next week**. The same sheet offers **Edit** and delete.
- **Undo**: finishing and deleting show **Undo** for six seconds. Only after that does the change reach the server, so an undone completion never awards stars or creates the next occurrence. Leaving the page sends waiting changes at once.

When you finish a recurring task, Tribu tells you when it comes back, for example **Done · next on Wed, 10/7**. The next occurrence counts from the due date, or from now when the task had no due date.

On touch screens, the task list shows a one-time tip about the swipes. Select **Got it** to hide it on this device.

### Without a network

If you finish a task while the device is offline, it stays done on screen, shows **Waiting for network**, and is sent once the connection is back.

Deleting a task offline works the same way after the undo time: the task stays hidden and the deletion is sent once the connection is back, but there is no **Waiting for network** marker for it.

Keep Tribu open until the connection returns. If you close the app or reload the page first, the waiting change is not sent and the task comes back; finish or delete it again. Creating and editing tasks need a connection. See [Install Tribu as an App: Offline behavior](Install-Tribu-as-a-PWA#offline-behavior).

## Recommended use

- Assign tasks when ownership matters.
- Use recurring tasks for chores and routines.
- Keep task titles short and action-focused.
- Use high priority sparingly so it still means something.
- Turn quick-capture notes into tasks when they need follow-up.

## Child accounts

Children see the tasks assigned to them. They can finish their own tasks, on the task list and on their own Today, but cannot create, edit, delete, or reassign tasks. They can suggest a task through **+**; an adult confirms it.

## Reminders

Overdue tasks can send a push reminder with **Done** and **Remind me in 1 hour** buttons. See [Notifications and Push](Notifications-and-Push#reminder-buttons).

## Troubleshooting

### A child cannot edit a task

This is expected. Use an adult or admin account for creating, editing, deleting, assigning, or changing sensitive fields.

### A recurring task did not create the next occurrence

- Check the recurrence setting on the task.
- If you just finished it, wait for the six-second undo window; the next occurrence is created when the completion reaches the server.

### A weekly duty task is missing or has the wrong person

- Tasks exist only for the coming seven days; later dates appear on their own once they come into range.
- A timed duty that was set up after its time today starts tomorrow.
- Check the week view: the date may be skipped, paused, or given to someone else. **Back to the usual person** undoes a single change; a pause ends from the duty's pause badge.

### A finished or deleted task came back

The change may have been undone, or it was still waiting for the network when the app was closed or reloaded. Finish or delete it again.

### A task reminder did not arrive

See [Notifications and Push](Notifications-and-Push) and confirm notification preferences and push setup.

## Related pages

- [Today and Navigation](Today-and-Navigation)
- [Quick Capture and Activity](Quick-Capture-and-Activity)
- [Notifications and Push](Notifications-and-Push)
- [Rewards](Rewards)
- [Self-Hosting: Phone Sync](Self-Hosting#phone-sync-caldav--carddav)
- [Troubleshooting](Troubleshooting)
