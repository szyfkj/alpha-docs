---
id: mobile-consolidate
title: Packing boxes on the phone
sidebar_position: 5
---

# Packing boxes on the phone

When you carry out a **Consolidate** task from the phone's **Warehouse Worker** home →
**Workflow Actions**, each new box needs its **DIMENSIONS & WEIGHT** before you can tap
**Finish packing**:

- **L (cm)**, **W (cm)** and **H (cm)** are all required, each above 0;
- **Wt (kg)** is required, above 0.

What's still missing is listed under the button, for example "Missing: box size (L×W×H),
box weight", and **Finish packing** stays disabled until it's filled in. The box
also needs packages in it ("no packages in this box") and a photo under **BOX PHOTOS**.

The size and weight are sent to the TMS with the new package.

<Staging source="wms#82">

The TMS is also told which original packages went into each box whole. Once the box
ships, those original packages follow the box's status in the TMS instead of staying at
their old status.

- In a task with **Unpack & repack allowed (拆包合箱)** whose boxes you finish one by one
  with **Finish packing**, the originals are unpacked and spread over the boxes, so no box
  holds a whole original and the originals don't follow any box. When there's only one
  box and the whole task is completed at once, every original follows that box.
- An original package the TMS can't find doesn't follow the box, but the box still
  finishes packing.
- Boxes finished before this change aren't updated: their original packages keep their
  old status.

</Staging>

## Printing the TMS label

After you tap **Finish packing**, the phone fetches that box's label from the TMS: the
subcontractor's label when a leg of the master waybill is assigned to one, otherwise the
label from the TMS's own template. The progress shows under the box:

- "Fetching the shipping label…": while the subcontractor hasn't booked the box yet, the
  phone asks again every 3 seconds, for up to 2 minutes. This runs on the phone, so you
  can carry on packing the next box.
- "Shipping label ready": it prints automatically when a Bluetooth printer is connected.
  The box's printer button (**Print label**) reprints it afterwards.
- "Label not ready, print later": no label within 2 minutes. Tap the box's printer button
  later to fetch and print it.
- When the TMS has no label for the box, the printer button keeps printing the WMS box
  label.
- Any other error shows as "Shipping label:" followed by the reason.

For a finished box, the printer button prints the TMS label. **Add box** prints nothing;
before a box is finished, its
printer button prints the WMS box label.

When a box's label is still being fetched and hasn't printed, tapping **Finish packing** on
another box, or completing the task, first asks **Label not printed yet**, for example "The
shipping label of DEMO-CONS-0001 hasn't printed yet. Finish this box anyway?". Tap **Keep
waiting** to stay on the page, or **Finish packing** (**Complete**) to go on. Once the task
is complete, a label that hasn't printed no longer prints by itself; reprint it from the box
later.

## Scanning carrier numbers to verify and pack

In **Collect & verify** (**SCAN ORIGINALS TO VERIFY**) and **Pack boxes** (**Scan an original
package into this box**), you can scan an original package's WMS package number or its
carrier number: the number on the subcontractor's label (the sub-package number in the TMS).
For example, when an original package is itself a box from an earlier consolidation with a
subcontractor's label on it, scan that label. Case doesn't matter. The page still shows the
WMS package number, for example "Verified DEMO-CONS-0001".

- Where the WMS gets the carrier number: when it fetches a finished box's TMS label, it
  saves that box's sub-package number.
- Original packages labelled before this, whose number the WMS hasn't saved: when a scanned
  number matches nothing in this warehouse, the phone asks the TMS once whether it's the
  sub-package number of one of this task's original packages. If it is, the scan counts as
  verified (or packed), and the number is saved so the next scan matches straight away.
- A carrier number that matches more than one package: "DEMO-0001 matches more than one
  package — scan the WMS package number". The page doesn't pick one; scan the WMS package
  number instead.
- A number that matches nothing: "DEMO-0001 is not part of this task — do not mix
  it in".

