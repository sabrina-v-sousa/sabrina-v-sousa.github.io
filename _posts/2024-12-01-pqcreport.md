---
title: "Post Quantum Cryptography Report"
layout: post
date: 2024-12-01 12:00
image: /assets/images/pqcss.png
headerImage: true
projects: true
hidden: false
description: "Final report for an intro to quantum computing course that I took in my final year of undergrad. I have been fascinated with post quantum cryptography since then!"
category: project
author: sabrinasousa
---

## Summary

<p>Final report for an intro to quantum computing course that I took in my final year of undergrad. I have been fascinated with post quantum cryptography since then!<br></p>

## Report

<iframe src="/assets/images/PQC_Final_Report.pdf"  
    width="810"
    height="810"
    frameborder="0"
    allowfullscreen="true"
    mozallowfullscreen="true"
    webkitallowfullscreen="true">
</iframe>

## Presentation

<p>I also did a presentation on post quantum cryptography in my masters program in January 2026 which focused on the same NIST PQC algorithmns as the report above.<br></p>

<iframe src="https://www.canva.com/design/DAHdWObul9c/cj5Olp8JXweArBb8Q4ju_w/view"  
    width="810"
    height="440"
    frameborder="0"
    allowfullscreen="true"
    mozallowfullscreen="true"
    webkitallowfullscreen="true">
</iframe>

<div style="position: relative; width: 100%; height: 0; padding-top: 56.2500%;
 padding-bottom: 0; box-shadow: 0 2px 8px 0 rgba(63,69,81,0.16); margin-top: 1.6em; margin-bottom: 0.9em; overflow: hidden;
 border-radius: 8px; will-change: transform;">
  <iframe loading="lazy" style="position: absolute; width: 100%; height: 100%; top: 0; left: 0; border: none; padding: 0;margin: 0;"
    src="https://www.canva.com/design/DAHdWObul9c/cj5Olp8JXweArBb8Q4ju_w/view?embed" allowfullscreen="allowfullscreen" allow="fullscreen">
  </iframe>
</div>
<a href="https:&#x2F;&#x2F;www.canva.com&#x2F;design&#x2F;DAHdWObul9c&#x2F;cj5Olp8JXweArBb8Q4ju_w&#x2F;view?utm_content=DAHdWObul9c&amp;utm_campaign=designshare&amp;utm_medium=embeds&amp;utm_source=link" target="_blank" rel="noopener">POST QUANTUM COMPUTING</a>

### Dilithium

<p>NIST released three PQC standards in 2024 based on three algorithms. The first is the <strong>CRYSTALS Dilithium algorithm</strong> which is a lattice-based signature scheme that relies on the difficulty of finding short vectors in lattices.<br></p>

#### There are 3 main components: 
<p>1. First a key generation algorithm generates a matrix, A of polynomial entries and then samples random secret key vectors. The second part of the public key, t is computed using the secret key vectors.</p>
<p>2. The second part is the signing procedure which uses a hash function on the message and matrix A of the key. Then there is rejection sampling to eliminate the dependency on the secret key for better security.</p>
<p>3. Finally, the third component is the verification step which uses the public key and the signature of the message to confirm the sender.<br></p>

<p>The specific lattice problem the algorithm takes advantage of is the Module Learning With Errors problem which is an essential hard problem in lattice-based cryptography for quantum computing and used for key compression. The benefits are that it is easy to implement securely and it needs to be optimized just once. Also, for the NIST submissions it is among the smallest total size of public key and signature.<br></p>

### Kyber

<p>The next algorithm was the <strong>CRYSTALS Kyber algorithm</strong>. This particular algorithm has contributions from a Canadian professor from the University of Waterloo, Dr. John Shanck. This algorithm is a public key encryption scheme with a similar lattice and hash approach to the Dilithium algorithm. It is a lattice based key encapsulation mechanism.<br></p>

#### There are again 3 main components:
<p>1. The key generation generates a matrix of polynomial entries which are compressed for the public key and randomly sampled for the secret key.</p>
<p>2. Then the encryption procedure takes blocks of 32 bytes which are modified by a Fujisaki-Okamoto transform to enhance the security to be chosen ciphertext attack secure. The message is then encrypted and compressed.</p>
<p>3. The decryption procedure decompresses and decrypts in a similar way with the secret key to retrieve the plaintext message.<br></p>

<p>The Kyber algorithm specifically uses the Ring Learning With Errors problem, another essential hard problem which has some advantages over the Module Learning With Errors problem including faster performance and longer messages. Kyber also has its own key exchange protocols that use hashes.<br></p>

### Sphincs+

<p>The third released standard was based on the <strong>Sphincs+ algorithm</strong> which is a stateless, hash-based signature framework. The hash-based signatures it creates are constructed using a Merkle tree where the one-time signature key pairs form leaf nodes which are randomly selected. SPHINCS+ uses a hypertree which is a tree of trees linked together with one-time signatures. The hypertree structure ensures there are enough leaf nodes that the same one isn't selected while still being a manageable size.<br></p>

<p>The benefits are the high levels of security for more niche situations such as when a signature must be valid for decades and there's no risk of the signature being reused, but it is very slow and has very large signatures.<br></p>

### Conclusion

<p>PQC faces several challenges compared to traditional cryptography, but organizations will gradually transition toward PQC standards to ensure long-term data security. It may seem too soon to think about quantum attacks, but government programs have been working on cryptographically useful quantum computers as early as 2014, which we know from the release of the US National Security Agency files by former contractor Edward Snowden, so really quantum development is quite uncertain and PQC should be implemented as soon as possible.<br></p>
