### LVM
![](https://github.com/patrickamsler/linux-notes/blob/master/images/lvm-layout.png?raw=true)

`pvs` list physical volumes

`vgs` list volume groups

`lvs` list the logical volumes

## Logic Volumes
* `lvcreate` richtet ein neues LV in einer VG ein.
* `lvdisplay `liefert Detailinformationen zu einem LV.
* `lvextend `vergrößert ein LV.
* `lvreduce `verkleinert ein LV.
* `lvremove `löscht ein LV.
* `lvrename `gibt dem LV einen neuen Namen.
* `lvscan `listet alle LVs auf.

## Physical Volumes
* `pvcreate `kennzeichnet eine Partition oder ein Device als PV.
* `pvdisplay `liefert Detailinformationen zu einem PV.
* `pvremove `entfernt die PV-Kennzeichnung eines ungenutzten PVs.
* `pvscan `listet alle PVs auf.

## Volume Group
* `vgchange `ändert die Attribute einer VG.
* `vgcreate `erzeugt eine neue VG aus einem oder mehreren PVs.
* `vgdisplay `liefert Detailinformationen zu einer VG.
* `vgextend `vergrößert eine VG um ein PV.
* `vgmerge `vereint zwei VGs