[← Back to Home](../README.md)

# LinkForge URL Shortener: System Architecture Overview
{: .no_toc}

**Table of Contents**
* TOC
{:toc}

## Summary
LinkForge is a distributed, high-throughput, low-latency URL shortening and link management service that converts long URLs into compact, shareable links and resolves them via HTTP redirects. To handle high read-to-write ratios efficiently, the architecture separates the write path (link creation) from the read path (redirection) and relies on distributed caching to achieve sub-20ms redirect latency.


[← Back to Home](../README.md)
