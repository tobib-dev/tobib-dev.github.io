---
layout: post
title: "Temporal: A Quick Overview"
date: 2026-12-07 01:09:17 -0600
categories: project breakdown
---

If you are on YouTube without premium, you might have come across some ads for Temporal. Or if you watch the English Premier League, you might have seen the Temporal Logo on the Crystal Palace kit. But you might have also found yourself asking, what does Temporal do?

Understanding Temporal can be a bit difficult at first, as it exists in a complex space and there was no standard method for solving the problem Temporal solves. I first came across Temporal at a local meetup event, and I initially thought it was just a retry platform. I left the event asking myself, “Why would I use that when I could just use Kafka?” It seemed to me like adding another step of complexity for a value I didn’t exactly see. But I couldn’t have been any more wrong; although Temporal does handle some retry, it is way more than that.

Temporal is self-described as a “Durable Execution Platform.” That sounds like a straightforward description, but you might still not understand what that means. Well, in simple terms, Temporal enables fail-proof execution of your workflow. Durability is an essential topic in modern computing; over the past few years, we have seen a stringent need for durability as most orgs now need a way to reliably deliver services to their users or clients. This was more pronounced with the rise of cloud solutions, which provided a means to scale (reduced latency, higher throughput, and greater uptime). Most times solution for increasing scale is straightforward: your API is slow serving requests; add a cache and index; you need to serve more traffic: provision additional nodes. However, durability is not so straightforward; increasing durability has always taken some combination of methods that could sometimes look arcane.

It usually took having replica nodes to survive a crash and increase system reliability, but if you were running some complex workflow while your system crashed, then that workflow would be lost. You can use a checkpointer to track the workflow status, but that would mean implementing complex logic and storing transient data in your storage volumes just to execute such workflows reliably. These solutions were typically costly as teams spend a lot of time on them instead of business logic and also tend to be very specific, which didn’t enable reuse for other services. 

Temporal believes transient data typically used with checkpointing shouldn’t be stored in a database; for one, disk-based databases’ reads and writes could be expensive, and secondly, databases aren’t the optimal storage option for transient data. Hence, Temporal solves these problems with its Durable Execution platform, abstracting the resiliency logic from teams and enabling them to focus on business logic. Temporal doesn’t completely eliminate these issues because networks are unreliable, as stated by Martin Kleppmann in Designing Data Intensive Applications:

> In fact, perfect durability does not exist: if all your hard disks and all your backups are destroyed at the same time, there is obviously nothing any database can do to save you. Instead, there are only various risk-reduction techniques,
> 

Temporal does, however, increase your durability up to scenarios that would normally not be considered unrealistic, such as a meteor destroying all your disks and backups at the same time.

Temporal solves this via the SDK and the server, which can be self-hosted or via Temporal Cloud options. I have seen Temporal being used majorly with building AI Agents and for trust-based workflows such as payments. However, Temporal is not limited to these use cases; it could be used for any complex workflow you need to be more durable, such as running batch tasks. I will be giving a brief outline of how the SDK works using a video-sharing project I built. I built a simple video-sharing project view-x; the focus here was not so much the video-sharing logic itself but more so how Temporal made some of the workflows durable. The project workflow was as below:

*user uploads video → video is uploaded to Cloudflare R2 staging bucket → Temporal runs a workflow to generate a thumbnail and preprocess the video in different resolutions → once completed, Temporal uploads to main bucket*

- Activity: An activity is the simplest routine; a set of activities combined together makes up a workflow. My activities for this app included generating a thumbnail, transcoding objects from other files such as `.mov` to `mp3` or `mp4` versions, packaging videos into segments across resolutions, a failed upload activity that cleans up resources in R2 and marks the upload in Postgres as failed, a remove video activity that deletes previously uploaded videos from R2, and finally publishing videos that moves the final video resources to the main bucket and updates the Postgres instance on the status.
- Workflow: A workflow is made up of one or more activities; in my case, there were two workflows, Publish and Delete videos. Delete video was made up of only the delete video activity, while Publish video combines pretty much all the other activities.
- Workers: A worker is, as the name describes, a process that runs some work, which in my case was inserting the activities and workflows in a task queue to run them at a given time.

The combination of all these processes makes the app upload workflow durable, allowing the app to survive a crash and retry when the app is later brought back online. See below for a test scenario:

<div style="width: 100%; max-width: 560px; aspect-ratio: 16 / 9; margin: 1.5rem auto;">
  <iframe
    src="https://www.youtube.com/embed/IhoykilpkF8"
    title="Temporal workflow for a video-sharing app"
    style="width: 100%; height: 100%; border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</div>


While this video provides a very simple case of how Temporal could increase durability, it could be enhanced further with the use of replicas. This enables your workflow to continue without the need for restarting servers supporting real-time durable execution. If you are interested in Temporal, check out [Temporal’s YouTube channel](https://www.youtube.com/c/Temporalio) and this article from Tom Wheeler about Durable Execution - [Definitive Guide to Durable Execution](https://temporal.io/blog/what-is-durable-execution)

Check out the links below for more on the demo:
- app: [viewx](viewx-production-be1992e1.up.railway.app)
- repo: [viewx-repo](https://github.com/tobib-dev/viewx)
