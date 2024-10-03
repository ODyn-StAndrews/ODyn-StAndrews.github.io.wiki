Transferring data between remote machines, such as from `PP/AN` to `della` (GFDL/Princeton machines) or from `ARCHER2` to `JASMIN` (NERC machines), or indeed any combination of these machines, is straightforward with Globus.

# Accessing Globus and adding identities
- Navigate to [globus.org](https://www.globus.org).
- Log-in with your chosen credentials; these could be  NOAA credentials, the credentials for another listed institution (e.g. Princeton University), or gmail or OrcID.
- Whatever credentials you use will become your *primary identity*.
	- Note that I log-in with my OrcID account because it is agnostic to institution (so I won't run into trouble if I lose access to my accounts for that institution). Your primary institution does not impact where and how you are allowed to transfer data, since all of your institutions are ultimately added as "identities".
- Under 'Settings', link additional "identities", i.e. institutions for which you have an affiliation and from whose servers you may wish to transfer data, such as NOAA, Princeton, or NERC. Note that you don't need to add your Primary Identity, which is already registered from your login.
	- See more info on adding identities [here](https://docs.globus.org/how-to/link-to-existing/)

# Globus collections
Globus works via "collections", which are established by institutions or individuals. They are locations on remote servers from which data can be transferred in and out. Some collections, such as those for NOAA, Princeton, or NERC, require authentication. In the Globus File Manager, collections, and directories therein, can be accessed, navigated, and transferred from/to with just a few simple button clicks

## GFDL-PPAN collection
**Location on host:** On PP/AN, the Globus collection is located at `/collab1/data_untrusted`, which is accessible from any PP/AN machine. For files to be accessible via Globus, they must first be transferred to this location on PP/AN. Users can create their own folder in this directory, i.e. with `mkdir First.Last`.  
**Name on Globus:** On Globus, this collection is called `noaardhpcs#ppan_untrusted`.  
**Authentication on Globus:** Authentication for this collection is via your RSA token.  

## Princeton della collection
**Location on host:** The `della` machine from Princeton University has a collection in the `/scratch/gpfs` directory. All `della` users have a directory there with a name corresponding to their username (e.g. `graemem`).  
**Name on Globus:** On Globus, this collection is called `Princeton Della /scratch/gpfs`.   
**Authentication on Globus:** Authentication for this collection is via your Single Sign-On account, including DUO 2FA.  

## JASMIN collection
**Location on host:** On `JASMIN`, the collection can access basically anywhere, including your home directory and any group workspaces to which you have access.  
**Name on Globus:** On Globus, this collection is called `JASMIN Default Collection`  
**Authentication on Globus:** Authentication for this collection is via the JASMIN Accounts Portal.  

## ARCHER2 collection
**Location on host:** On `ARCHER2`, the collection can access basically anywhere, including your home directory and any project directories you have permissions for, e.g. `/work/e786/e786/shared`.  
**Name on Globus:** On Globus, this collection is called `Archer2 file systems`  
**Authentication on Globus:** Authentication for this collection is via SAFE.  

# Initiating a Globus transfer
- In the Globus File Manager tab, create a split panel screen using the icons in the top right.
- In the left panel, search for the collection that you wish to transfer *from*.
	- For any protected collections, you will be asked to authenticate. This will happen even if your Primary Identity is from the same institution (e.g. even if I am logged in via my NOAA account, I will still have to re-authenticate when trying to access the `noaardhpcs#ppan_untrusted` collection)
	- Navigate to the relevant directory within this collection either using the Path bar, or clicking through the directory structure.
- In the right panel, search for the collection that you wish to transfer *to* (may require additional authentication).
	- Navigate to the relevant path, as before.
- On the left lower panel, select the folder(s) or file(s) that you wish to transfer.
- Select from any number of options in the central 'Transfer and Timer Options' drop-down, e.g. elect to "sync" the files in the two collections so that only new or changed files are transferred.
- Click "Start". The transfer will now take place in the background. You can track progress in the Activity tab, but otherwise do not need to supervise the transfer in any way.

# Transferring to `/collab1/data_untrusted` on PPAN 
## Instructions relevant only for to NOAA-GFDL
The GFDL-PPAN collection is located at `/collab1/data_untrusted`. For data to be accessible on Globus (and thus transferred to other remote machines), data on PP/AN must first be transferred into this directory. Users have `write` permissions in `/collab1/data_untrusted`, so can create their own folders.

**Transfer to `collab1` may first require `dmget` to retrieve files from tape.**

This transfer is *internal* on PP/AN, so can be done in a number of ways, including `gcp` and `rsync`. My preferred approach is to use `rsync` and to conserve the absolute file path. For example:
```
rsync --ignore-existing -vrR /archive/Graeme.Macgilchrist/path/to/files*/*.nc /collab1/data_untrusted/Graeme.MacGilchrist/.
```
This command will create and fill a path, starting with `/archive/...`, under the `Graeme.Macgilchrist` directory in `/collab1`. The option `ignore-existing` means that it will only transfer files that are not already present.

`gcp` on the other hand has the advantage of being able to submit as a batch job.