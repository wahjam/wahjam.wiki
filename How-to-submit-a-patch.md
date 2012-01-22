Please send patch emails to wahjam@googlegroups.com.

> Please do **not** use github pull requests - the developers only review patches on the mailing list.

Send patches **inline** so that developers can reply with comments.

> Please do **not** send patches in attachments.

Include a `Signed-off-by:` line with your full real name, see [SubmittingPatches 1.12](http://git.kernel.org/?p=linux/kernel/git/torvalds/linux-2.6.git;a=blob;f=Documentation/SubmittingPatches;h=689e2371095cc5dfea9927120009341f369159aa;hb=f6f94e2ab1b33f0082ac22d71f66385a60d8157f#l297) for details.  Example:

`Signed-off-by: Stefan Hajnoczi <stefanha@gmail.com>`

Add a version number if you need to resend patches, for example `[PATCH v2] Fix closing About dialog`.

> This makes it easy to identify the latest version of your patch on the mailing list.

## Git commands

The suggested way of sending patches is using git-send-email(1):

`$ git send-email --to=wahjam@googlegroups.com --cover-letter --annotate master..`

You can also install and use [git-publish(1)](https://github.com/stefanha/git-publish), which makes it easier to resend your patches after you've addressed review comments:

`$ git publish --to=wahjam@googlegroups.com`