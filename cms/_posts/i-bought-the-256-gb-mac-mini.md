---
title: I Thought 256 GB Would Be Enough
slug: 256-gb-mac-mini
summary: 256 GB seemed like plenty of room for my side projects. Then I set up a CI runner on my Mac mini. Eventually I moved Colima to an external SSD.
date: 2026-12-27T19:35:00.000Z
openGraphImage: https://loficode.com/media/256-gb-mac-mini-16-9.png
tags:
  - macos
  - colima
  - docker
  - programming
---
I bought an M4 Mac mini back in 2025 when it was cheap. I opted for the base model with 256 GB of storage.

I use it to work on this blog and other side projects. How much space could a bunch of text files possibly take up?

I recently set up a GitHub Actions runner on the mini for one of those other projects. One of the nice things about hosting my own CI runner is that I can continue to run out of disk space even when I'm not using my computer.

## Where the hell is all my storage going?

Take this blog for example. The file you're reading is a few kilobytes of Markdown. If I want to run a local copy of DynamoDB to work on the blog, I run `make up` and Docker downloads an entire database.

When I'm done, I run `make down`. Docker hangs onto the image, which is a perfectly reasonable thing to do. I'd be pretty annoyed if I had to download DynamoDB every time I wanted to work on my blog.

Go makes a similar decision about the dependencies I use. So does npm... and ruby... and python... And every time my Mac builds a Docker image there's a pretty good chance some of that work will come in handy the next time it builds one.

I'm perfectly happy to trade a little bit of disk space to avoid doing the same work over and over again. I just didn't necessarily realize I'd need to automate the cleanup.

## I'd like my disk space back now please

![Big clean up](https://i.makeagif.com/media/12-28-2026/fnVZfN.gif#large)

I wrote a little shell script, aptly named [big-cleanup.sh](https://github.com/codypotter/dotfiles/blob/main/shared/big-cleanup.sh), to go through and clean up a bunch of these caches for me.

Docker took a little more convincing.

I use [Colima](https://github.com/abiosoft/colima) to run Docker on macOS. Colima spins up a little Linux VM for Docker to run in. That VM has its own virtual disk which lives on my considerably less virtual disk.

As I pulled images and built new ones, Colima's disk kept eating up more and more of the 256 GB I'd given myself to work with.

Here's what my script runs to [clean up Docker](https://docs.docker.com/reference/cli/docker/system/prune/). If you want to borrow this, just be ready to accept its going to nuke everything. It deletes all stopped containers, including anything you've stored in them outside of a volume or bind mount. It also removes unused images, unused networks and build cache. The `-f` is me giving Docker permission to do all of this without asking me if I'm sure.

```bash
docker system prune -af
```

![Holy shit, that's Docker system prune as fuck](/assets/images/docker-system-prune.png)

The particularly annoying thing about freeing up disk space inside of a virtual machine is that you've freed up disk space inside of a virtual machine. As far as macOS is concerned, the file containing that virtual disk can still be taking up just as much space as it was before you deleted everything.

So I had to [ask Colima to give that space back](https://www.colima.run/docs/faq/).

```bash
colima ssh -- sudo fstrim -a
```

`fstrim` asks the underlying storage device to discard blocks the filesystem is no longer using. Colima is supposed to do this automatically on startup, but I'd like my disk space back now please.

## Didn't I just fucking do this?

The cleanup script worked. Unfortunately, a fair amount of the stuff I was deleting was stuff I'd need again the next time I sat down to write some code.

And a CI job could beat me to it.

I got curious about how often I was doing this, so I wrote [another script](https://github.com/codypotter/dotfiles/blob/main/shared/disk-space-warning.zsh). Every time I open a terminal it tells me how much storage I have left and how long it's been since I last ran my cleanup script.

If I have less than 25 GB left it turns red and conveniently prints out the command I need to run. So...

## I bought a hard drive

I found a 1 TB SanDisk portable SSD on sale at Costco for about $200.

The nice thing about having all of Docker's shit on one virtual disk is that I could put that disk somewhere else.

I created a volume on the SSD called `Dev`, gave each user account its own directory and added this to my shell configuration.

```bash
export COLIMA_HOME="/Volumes/Dev/colima/${USER:-$(id -un)}"
```

I also added a little wrapper around the `colima` command.

```zsh
colima() {
  if [[ ! -d $COLIMA_HOME || ! -w $COLIMA_HOME ]]; then
    print -u2 "colima: $COLIMA_HOME is missing or not writable. Is the SSD plugged in?"
    return 1
  fi

  command colima "$@"
}
```

I'd prefer to find out that I've unplugged my SSD before attempting to start a virtual machine on it.

I gave the new VM a 60 GiB disk. If Docker fills it up, at least I can still use my computer.

```bash
colima start --cpus 4 --memory 4 --disk 60
```

If you're following along at home and doing this with an existing Colima installation, keep in mind that changing `COLIMA_HOME` doesn't automagically move your existing VM or any of your Docker volumes over to the new drive.

I did manage to confuse Docker in the process. I ran `make up` to start DynamoDB and Docker asked me if the daemon was running. It was. Docker was looking for it on the wrong hard drive.

My `colima` context still pointed at `~/.colima/default/docker.sock`. I updated it to point at the socket on the SSD.

```bash
docker context update colima --docker "host=unix://$COLIMA_HOME/default/docker.sock"
```

I ran `make up` again. Docker downloaded DynamoDB.

I've put [the scripts and my Colima configuration in my dotfiles](https://github.com/codypotter/dotfiles) if you happen to have made the same purchasing decision I did.

I still have the little disk space indicator in my terminal, and now I'm curious how long it'll take me to fill up a terabyte.
