---
id: move-tasks
title: Recommended locations and move tasks
sidebar_position: 3
staging: wms#26
---

# Recommended locations and move tasks

When you receive a package, it goes into a **Temporary location** first. WMS also
suggests a **Recommended location** and creates a move task to take the package from the
temporary location to the recommended one. Workers then complete those tasks on their
phone under **Move**.

## Recommended location

On the **Inbound** page, once the dimensions and weight are filled in, a read-only
**Recommended location** appears next to **Temporary location**, with the reason for the
choice. Until then it says "Shown once dimensions and weight are filled in". The
recommendation is chosen in this order:

1. **Holds this customer's packages and has room:** a location that already holds packages
   with the same **Sender account code** and has enough remaining volume and weight for this
   package. When several qualify, the one with the most room left wins.
2. **Next to this customer's packages:** otherwise, the nearest location beside one of
   them (same zone and aisle, one position over, then two, and so on).
3. **Empty location that fits best:** otherwise, the empty location that fits the package
   most tightly.

Only locations of type **Bin**, **Shelf** or **Rack** in status **Available** or
**Occupied** are recommended. A location with no **Max Volume (cm³)** or **Max Weight (kg)** set
(0) counts as unlimited for that measure. When nothing has enough room, it says "No location
with enough room".

<Staging source="wms#68">

The recommendation is never the **Temporary location** you entered. Even when the temporary
location already holds this customer's packages, or is the empty location that fits best, it
is skipped and the next rule applies. Changing the temporary location works the
recommendation out again.

When none of the three rules finds a location, there is a fourth:

4. **Has the most room left (no empty location):** the location with room for the package
   and the most remaining volume (then remaining weight), even if it holds other customers'
   packages.

"No location with enough room" appears only when no location has room for the package.

</Staging>

<Staging source="wms#38">

**Recommended location** is now a field you can edit instead of read-only text. The
recommendation fills it in, and you can change it to another location by typing or scanning
a location code. Once you've changed it, editing the dimensions or weight no longer
overwrites your choice, and the field says "Changed by hand: the move task goes here". Tap
**Use recommended C-01-02** to put the recommendation back. Switching warehouse or scanning
a new package fills in the recommendation again.

**Recommended location** is required:

- While the recommendation is being worked out, the **Receive Package** button reads
  "Calculating the recommended location…" and can't be tapped.
- When no location has enough room, type or scan one yourself.

The field accepts the same locations that can be recommended: type **Bin**, **Shelf** or
**Rack**, status **Available** or **Occupied**, in the selected warehouse. Any other location
shows "C-01-03 can't be used here: only available bins, shelves and racks in this warehouse"
and is rejected when you tap **Receive Package**.

</Staging>

**Temporary location** works as **Location** did before: scan or type it, only **Bin**
locations are accepted, and it defaults to the location this device used last. See
[Receiving packages](./receiving.md).

## The move task created at receive

When you tap **Receive Package**, WMS works out the recommended location again from the
locations' current contents, then places the package in the temporary location:

- If the recommended location differs from the temporary one, a pending **Move Location**
  task is created (from the temporary location to the recommended one), and the message
  says "Move task created: to C-01-02."
- If they're the same, or there's no recommended location, no task is created.
- If the recommendation can't be worked out, the package is still received.

<Staging source="wms#38">

The move task now goes to the location in the **Recommended location** field, and tapping
**Receive Package** no longer works the recommendation out again: a task is created when that
location differs from the temporary location, and none when they're the same.

</Staging>

<Staging source="wms#68">

**Recommended location** can't be the temporary location. Entering the temporary location's
code shows "A-01-01 is the temporary location: the recommended location must be a different
one", and the package can't be received until you enter another location. So every package
you receive gets a move task.

</Staging>

The tasks also show on the console's **Workflows** page.

## Completing move tasks on the phone

**Warehouse Worker** home → **Move** (Move a package from one location to another). At the
top, **Move tasks (2)** lists the open tasks, each with the package number and
"temporary location → recommended location".

Tap a task to fill in the **Package** and the **Destination** (the recommended location).
You can change the destination if needed, then tap **Move Package**: the task is completed
and leaves the list.

Moving a package that has an open move task completes that task even if you scanned the
package directly instead of tapping the task, and no extra workflow is created.

<Staging source="wms#77">

This applies only to a move task that lists that one package. The move tasks created at
receive and after a consolidation list one package each, but a move task created on the
console's **Workflows** page can list several. Scanning one of its packages and moving it
moves only that package, in a workflow of its own; the task stays open and its other
packages keep their locations.

</Staging>
