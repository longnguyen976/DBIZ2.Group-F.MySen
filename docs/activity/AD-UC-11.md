# Activity Diagram: AD-UC-11 Post & Browse Social Gallery

| Field | Value |
| :---- | :---- |
| AD ID | AD-UC-11 |
| Use case | UC-11 Post & Browse Social Gallery |
| Feature | F-05 Partner Platform & Event Management |
| Primary actor | Visitor / GenZ Customer (secondary actor: Staff & Admin, who moderate posts) |
| Lanes | Visitor / GenZ Customer · Staff & Admin · MySen App Platform · Cloud Storage / CDN |
| Inputs (L3-L5) | Context Diagram v<n> · Use Case Diagram v<n> · Sequence: S-11a, S-11b, S-11c (UC-11 sequence diagrams) · W1 rows FR-05-01 to FR-05-03 |
| Trigger | The visitor taps Post (post flow), reports a post (report flow) or opens the Social Gallery tab (browse flow). |
| Preconditions | The visitor is signed in. The photo storage on Cloud Storage / CDN is reachable. |
| Success end state | A clean post is published to the feed. A flagged or reported post is held hidden until Staff decide. The visitor sees published posts, newest first. |
| Failure end state(s) | Upload failed: no post is created and the visitor can retry or cancel. Post violates the rules: removed and the author is notified. No published posts on the first page: the visitor sees "gallery is empty". No more posts on a later page: the visitor sees "no more posts". |
| FRs covered | FR-05-01, FR-05-02, FR-05-03 |
| Business rules applied | none found in the workbook \[NEEDS CLARIFICATION: see section 6 \#7\] |
| Version / status | v1.0 · Draft |
| Author | Trần Hương Ly (owner of F-05) |

## 1\. Diagram

&nbsp;

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1660 1760" width="1660" height="1760" font-family="Arial, Helvetica, sans-serif">
<defs><marker id="ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#333"/></marker></defs>
<rect width="1660" height="1760" fill="#fff"/>
<rect x="0" y="0" width="320" height="1760" fill="#eef4ff" stroke="#9aa" stroke-width="1"/>
<rect x="0" y="0" width="320" height="36" fill="#dfe6ee" stroke="#9aa"/>
<text x="160.0" y="23" text-anchor="middle" font-size="15" font-weight="bold" fill="#222">Visitor / GenZ Customer</text>
<rect x="320" y="0" width="280" height="1760" fill="#f3f0ff" stroke="#9aa" stroke-width="1"/>
<rect x="320" y="0" width="280" height="36" fill="#dfe6ee" stroke="#9aa"/>
<text x="460.0" y="23" text-anchor="middle" font-size="15" font-weight="bold" fill="#222">Staff &amp; Admin</text>
<rect x="600" y="0" width="800" height="1760" fill="#eefaf1" stroke="#9aa" stroke-width="1"/>
<rect x="600" y="0" width="800" height="36" fill="#dfe6ee" stroke="#9aa"/>
<text x="1000.0" y="23" text-anchor="middle" font-size="15" font-weight="bold" fill="#222">MySen App Platform</text>
<rect x="1400" y="0" width="260" height="1760" fill="#fff6e8" stroke="#9aa" stroke-width="1"/>
<rect x="1400" y="0" width="260" height="36" fill="#dfe6ee" stroke="#9aa"/>
<text x="1530.0" y="23" text-anchor="middle" font-size="15" font-weight="bold" fill="#222">Cloud Storage / CDN</text>
<circle cx="160" cy="95" r="8" fill="#222"/>
<polygon points="160,146 169,155 160,164 151,155" fill="#fff" stroke="#333" stroke-width="1.5"/>
<rect x="70.0" y="204.5" width="180" height="61" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="160" y="223.5" text-anchor="middle" font-size="12" fill="#111">Select photo, write</text>
<text x="160" y="238.5" text-anchor="middle" font-size="12" fill="#111">caption, tag location and</text>
<text x="160" y="253.5" text-anchor="middle" font-size="12" fill="#111">tap Post</text>
<rect x="895.0" y="212.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="985" y="231.0" text-anchor="middle" font-size="12" fill="#111">Send photo to storage</text>
<text x="985" y="246.0" text-anchor="middle" font-size="12" fill="#111">(FR-05-01)</text>
<rect x="1440.0" y="212.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="1530" y="231.0" text-anchor="middle" font-size="12" fill="#111">Store photo and return its</text>
<text x="1530" y="246.0" text-anchor="middle" font-size="12" fill="#111">URL (FR-05-01)</text>
<polygon points="985,298 1065,340 985,382 905,340" fill="#fff8d8" stroke="#8a6d00" stroke-width="1.5"/>
<text x="985" y="344" text-anchor="middle" font-size="11.5" fill="#111">Upload result?</text>
<rect x="610.0" y="317.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="700" y="336.0" text-anchor="middle" font-size="12" fill="#111">Show upload error, no post</text>
<text x="700" y="351.0" text-anchor="middle" font-size="12" fill="#111">created (FR-05-01)</text>
<polygon points="160,298 240,340 160,382 80,340" fill="#fff8d8" stroke="#8a6d00" stroke-width="1.5"/>
<text x="160" y="344" text-anchor="middle" font-size="11.5" fill="#111">Retry or cancel?</text>
<circle cx="160" cy="440" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="160" cy="440" r="5" fill="#222"/>
<rect x="895.0" y="417.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="985" y="436.0" text-anchor="middle" font-size="12" fill="#111">Save post with user_id and</text>
<text x="985" y="451.0" text-anchor="middle" font-size="12" fill="#111">timestamp (FR-05-01)</text>
<polygon points="985,503 1065,545 985,587 905,545" fill="#fff8d8" stroke="#8a6d00" stroke-width="1.5"/>
<text x="985" y="543" text-anchor="middle" font-size="11.5" fill="#111">Automated filter</text>
<text x="985" y="555" text-anchor="middle" font-size="11.5" fill="#111">result?</text>
<rect x="610.0" y="522.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="700" y="541.0" text-anchor="middle" font-size="12" fill="#111">Publish post to the public</text>
<text x="700" y="556.0" text-anchor="middle" font-size="12" fill="#111">feed (FR-05-01)</text>
<circle cx="700" cy="625" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="700" cy="625" r="5" fill="#222"/>
<rect x="895.0" y="627.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="985" y="646.0" text-anchor="middle" font-size="12" fill="#111">Hold post hidden and add to</text>
<text x="985" y="661.0" text-anchor="middle" font-size="12" fill="#111">moderation queue (FR-05-02)</text>
<circle cx="160" cy="685" r="8" fill="#222"/>
<rect x="70.0" y="734.5" width="180" height="31" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="160" y="753.5" text-anchor="middle" font-size="12" fill="#111">Report a post as violating</text>
<rect x="610.0" y="719.5" width="180" height="61" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="700" y="738.5" text-anchor="middle" font-size="12" fill="#111">Hide reported post</text>
<text x="700" y="753.5" text-anchor="middle" font-size="12" fill="#111">immediately and add to</text>
<text x="700" y="768.5" text-anchor="middle" font-size="12" fill="#111">queue (FR-05-02)</text>
<polygon points="985,741 994,750 985,759 976,750" fill="#fff" stroke="#333" stroke-width="1.5"/>
<rect x="370.0" y="827.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="460" y="846.0" text-anchor="middle" font-size="12" fill="#111">Review post, photo and</text>
<text x="460" y="861.0" text-anchor="middle" font-size="12" fill="#111">reports in the queue</text>
<polygon points="460,918 540,960 460,1002 380,960" fill="#fff8d8" stroke="#8a6d00" stroke-width="1.5"/>
<text x="460" y="958" text-anchor="middle" font-size="11.5" fill="#111">Post violates</text>
<text x="460" y="970" text-anchor="middle" font-size="11.5" fill="#111">the rules?</text>
<rect x="610.0" y="937.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="700" y="956.0" text-anchor="middle" font-size="12" fill="#111">Remove post and notify</text>
<text x="700" y="971.0" text-anchor="middle" font-size="12" fill="#111">author (FR-05-02)</text>
<circle cx="985" cy="960" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="985" cy="960" r="5" fill="#222"/>
<rect x="610.0" y="1039.5" width="180" height="61" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="700" y="1058.5" text-anchor="middle" font-size="12" fill="#111">Make post public: publish a</text>
<text x="700" y="1073.5" text-anchor="middle" font-size="12" fill="#111">held post or restore a</text>
<text x="700" y="1088.5" text-anchor="middle" font-size="12" fill="#111">reported post (FR-05-02)</text>
<circle cx="985" cy="1070" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="985" cy="1070" r="5" fill="#222"/>
<circle cx="160" cy="1160" r="8" fill="#222"/>
<rect x="70.0" y="1214.5" width="180" height="31" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="160" y="1233.5" text-anchor="middle" font-size="12" fill="#111">Open Social Gallery tab</text>
<polygon points="985,1221 994,1230 985,1239 976,1230" fill="#fff" stroke="#333" stroke-width="1.5"/>
<rect x="895.0" y="1279.5" width="180" height="61" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="985" y="1298.5" text-anchor="middle" font-size="12" fill="#111">Query published posts,</text>
<text x="985" y="1313.5" text-anchor="middle" font-size="12" fill="#111">newest first, one page</text>
<text x="985" y="1328.5" text-anchor="middle" font-size="12" fill="#111">(FR-05-03)</text>
<polygon points="985,1373 1065,1415 985,1457 905,1415" fill="#fff8d8" stroke="#8a6d00" stroke-width="1.5"/>
<text x="985" y="1413" text-anchor="middle" font-size="11.5" fill="#111">Published posts</text>
<text x="985" y="1425" text-anchor="middle" font-size="11.5" fill="#111">found?</text>
<rect x="610.0" y="1392.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="700" y="1411.0" text-anchor="middle" font-size="12" fill="#111">Show message: gallery is</text>
<text x="700" y="1426.0" text-anchor="middle" font-size="12" fill="#111">empty (FR-05-03)</text>
<circle cx="700" cy="1500" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="700" cy="1500" r="5" fill="#222"/>
<rect x="1200.0" y="1392.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="1290" y="1411.0" text-anchor="middle" font-size="12" fill="#111">Show message: no more posts</text>
<text x="1290" y="1426.0" text-anchor="middle" font-size="12" fill="#111">(FR-05-03)</text>
<circle cx="1290" cy="1500" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="1290" cy="1500" r="5" fill="#222"/>
<rect x="1440.0" y="1507.0" width="180" height="46" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="1530" y="1526.0" text-anchor="middle" font-size="12" fill="#111">Serve photo thumbnails by</text>
<text x="1530" y="1541.0" text-anchor="middle" font-size="12" fill="#111">URL (FR-05-01)</text>
<rect x="895.0" y="1604.5" width="180" height="31" rx="9" fill="#fff" stroke="#3b5b8c" stroke-width="1.5"/>
<text x="985" y="1623.5" text-anchor="middle" font-size="12" fill="#111">Show photo grid (FR-05-03)</text>
<polygon points="160,1578 240,1620 160,1662 80,1620" fill="#fff8d8" stroke="#8a6d00" stroke-width="1.5"/>
<text x="160" y="1618" text-anchor="middle" font-size="11.5" fill="#111">Reached end of</text>
<text x="160" y="1630" text-anchor="middle" font-size="11.5" fill="#111">the page?</text>
<circle cx="160" cy="1715" r="9" fill="#fff" stroke="#222" stroke-width="1.5"/><circle cx="160" cy="1715" r="5" fill="#222"/>
<path d="M160,103.0 L160,146.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M160,164.0 L160,204.5" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M250.0,235 L895.0,235" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M1075.0,235 L1440.0,235" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M1530,258.0 L1530,340 L1065.0,340" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M985,382.0 L985,417.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="991.8" y="388" width="54.4" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="1019" y="400" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[stored]</text>
<path d="M905.0,340 L790.0,340" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="800.0" y="322" width="95.0" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="847.5" y="334" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[upload failed]</text>
<path d="M610.0,340 L240.0,340" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M160,382.0 L160,431.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="168.8" y="386" width="54.4" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="196" y="398" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[cancel]</text>
<path d="M80.0,340 L22,340 L22,155 L151.0,155" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="27.7" y="321" width="48.6" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="52" y="333" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[retry]</text>
<path d="M985,463.0 L985,503.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M905.0,545 L790.0,545" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="805.8" y="527" width="83.39999999999999" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="847.5" y="539" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[not flagged]</text>
<path d="M700,568.0 L700,616.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M985,587.0 L985,627.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="984.9" y="592" width="60.199999999999996" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="1015" y="604" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[flagged]</text>
<path d="M985,673.0 L985,741.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M160,693.0 L160,734.5" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M250.0,750 L610.0,750" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M790.0,750 L976.0,750" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M985,759.0 L985,850 L550.0,850" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M460,873.0 L460,918.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M540.0,960 L610.0,960" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="542.0" y="942" width="66.0" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="575.0" y="954" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[violates]</text>
<path d="M790.0,960 L976.0,960" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M460,1002.0 L460,1070 L610.0,1070" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="467.4" y="1008.0" width="89.2" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="512" y="1020.0" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[no violation]</text>
<path d="M790.0,1070 L976.0,1070" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M160,1168.0 L160,1214.5" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M250.0,1230 L976.0,1230" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M985,1239.0 L985,1279.5" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M985,1340.5 L985,1373.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M905.0,1415 L790.0,1415" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="791.3" y="1397" width="112.39999999999999" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="847.5" y="1409" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[none, first page]</text>
<path d="M700,1438.0 L700,1491.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M1065.0,1415 L1200.0,1415" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="1076.3" y="1397" width="112.39999999999999" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="1132.5" y="1409" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[none, later page]</text>
<path d="M1290,1438.0 L1290,1491.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M985,1457.0 L985,1530 L1440.0,1530" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="996.7" y="1469.0" width="48.6" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="1021" y="1481.0" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[found]</text>
<path d="M1530,1553.0 L1530,1620 L1075.0,1620" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M895.0,1620 L240.0,1620" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<path d="M160,1662.0 L160,1706.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="168.7" y="1668" width="106.6" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="222" y="1680" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[stops scrolling]</text>
<path d="M80.0,1620 L22,1620 L22,1135 L985,1135 L985,1221.0" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="miter" marker-end="url(#ar)"/>
<rect x="68.30000000000001" y="1116" width="83.39999999999999" height="16" fill="#fff" fill-opacity="0.92" rx="3"/>
<text x="110" y="1128" text-anchor="middle" font-size="11" fill="#7a1f1f" font-weight="bold">[reached end]</text>
</svg>

<details>
<summary>Mermaid source of the same diagram (edit here, then redraw the picture above)</summary>

```mermaid
swimlane-beta TB
subgraph VIS["Visitor / GenZ Customer"]
start@{ shape: sm-circ }
m1{" "}
v1("Select photo, write caption, tag location and tap Post")
d5{"Retry or<br>cancel?"}
start2@{ shape: sm-circ }
v2("Report a post as violating")
start3@{ shape: sm-circ }
v3("Open Social Gallery tab")
d6{"Reached end<br>of the page?"}
end
subgraph STF["Staff & Admin"]
o1("Review post, photo and reports in the queue")
d4{"Post violates<br>the rules?"}
end
subgraph SYS["MySen App Platform"]
s1("Send photo to storage (FR-05-01)")
d1{"Upload<br>result?"}
s3("Show upload error, no post created (FR-05-01)")
s4("Save post with user_id and timestamp (FR-05-01)")
d2{"Automated filter<br>result?"}
s6("Publish post to the public feed (FR-05-01)")
s7("Hold post hidden and add to moderation queue (FR-05-02)")
s8("Hide reported post immediately and add to queue (FR-05-02)")
mq{" "}
s9("Remove post and notify author (FR-05-02)")
s10("Make post public: publish a held post or restore a reported post (FR-05-02)")
mp{" "}
s11("Query published posts, newest first, one page (FR-05-03)")
d3{"Published<br>posts found?"}
s13("Show photo grid (FR-05-03)")
s14("Show message: gallery is empty (FR-05-03)")
s15("Show message: no more posts (FR-05-03)")
stop1@{ shape: fr-circ }
stop2@{ shape: fr-circ }
stop3@{ shape: fr-circ }
stop4@{ shape: fr-circ }
stop5@{ shape: fr-circ }
stop6@{ shape: fr-circ }
stop7@{ shape: fr-circ }
end
subgraph CDN["Cloud Storage / CDN"]
c1("Store photo and return its URL (FR-05-01)")
c2("Serve photo thumbnails by URL (FR-05-01)")
end
start --> m1 --> v1 --> s1 --> c1 --> d1
d1 -->|"[upload failed]"| s3 --> d5
d5 -->|"[retry]"| m1
d5 -->|"[cancel]"| stop6
d1 -->|"[stored]"| s4 --> d2
d2 -->|"[not flagged]"| s6 --> stop1
d2 -->|"[flagged]"| s7 --> mq
start2 --> v2 --> s8 --> mq
mq --> o1 --> d4
d4 -->|"[violates]"| s9 --> stop2
d4 -->|"[no violation]"| s10 --> stop3
start3 --> v3 --> mp --> s11 --> d3
d3 -->|"[none, first page]"| s14 --> stop4
d3 -->|"[none, later page]"| s15 --> stop7
d3 -->|"[found]"| c2 --> s13 --> d6
d6 -->|"[reached end]"| mp
d6 -->|"[stops scrolling]"| stop5
```

</details>

&nbsp;

Reading notes:

- **Three flows, three initial nodes.** (1) Post a photo from start. (2) Report a post from start2. (3) Browse the feed from start3. The flows are **not connected by a control flow**. They depend on each other only through stored posts: s6 publishes a post; s11 reads published posts; s8 hides one.  
- **Merge m1** receives the start of the post flow and the retry after an upload error. **Merge mq** receives two flows into one moderation queue: a post flagged by the automated filter and a post hidden after a report. **Merge mp** receives the start of the browse flow and the "next page" loop.  
- **Upload error has an exit.** After s3 the visitor decides at d5: retry goes back to m1, cancel ends the post flow at stop6.  
- **Empty feed vs end of feed.** d3 has two "none" guards. On the first page the feed is empty (s14). On a later page the visitor has reached the last post (s15), so the gallery is not reported as empty.  
- **Publish only after the filter.** s6 is reached only when d2 answers "not flagged". A flagged post is hidden at once (s7), as FR-05-02 requires.  
- **No fork, no join.** All branches end in activity finals.  
- **Lane mapping.** Backend, database and the auto-filter are inside "MySen App Platform" (black-box view). The moderator is "Staff & Admin" (see section 6 \#4).

## 2\. Node trace

| Node | Kind | Text | Traces to |
| :---- | :---- | :---- | :---- |
| v1 | Action (Visitor lane) | Select photo, write caption, tag location and tap Post | FR-05-01 (FE row: post screen) |
| s1 | Action | Send photo to storage | FR-05-01 |
| c1 | Action (CDN lane) | Store photo and return its URL | FR-05-01 (INT row: Cloud Storage/CDN) |
| d1 | Decision | Upload result? | FR-05-01 (see section 6 \#1) |
| s3 | Action | Show upload error, no post created | FR-05-01 (see section 6 \#1) |
| d5 | Decision (Visitor lane) | Retry or cancel? | FR-05-01 (see section 6 \#1) |
| s4 | Action | Save post with user\_id and timestamp | FR-05-01 (BE row: save post) |
| d2 | Decision | Automated filter result? | FR-05-02 (condition "flagged by the automated filter") |
| s6 | Action | Publish post to the public feed | FR-05-01 |
| s7 | Action | Hold post hidden and add to moderation queue | FR-05-02 (BE row: moderation queue \+ rule engine) |
| v2 | Action (Visitor lane) | Report a post as violating | FR-05-02 (FE row: report button) |
| s8 | Action | Hide reported post immediately and add to queue | FR-05-02 (see section 6 \#8) |
| o1 | Action (Staff lane) | Review post, photo and reports in the queue | FR-05-02 ("manual review") |
| d4 | Decision | Post violates the rules? | FR-05-02 (see section 6 \#2) |
| s9 | Action | Remove post and notify author | FR-05-02 (see section 6 \#2, \#9) |
| s10 | Action | Make post public: publish a held post or restore a reported post | FR-05-02 (see section 6 \#2, \#9) |
| v3 | Action (Visitor lane) | Open Social Gallery tab | FR-05-03 (FE row: photo feed) |
| s11 | Action | Query published posts, newest first, one page | FR-05-03 (BE row: query, pagination) |
| d3 | Decision | Published posts found? | FR-05-03 |
| c2 | Action (CDN lane) | Serve photo thumbnails by URL | FR-05-01 (INT row; see section 6 \#5) |
| s13 | Action | Show photo grid | FR-05-03 |
| s14 | Action | Show message: gallery is empty | FR-05-03 (see section 6 \#6) |
| s15 | Action | Show message: no more posts | FR-05-03 (see section 6 \#6) |
| d6 | Decision | Reached end of the page? | FR-05-03 (FE row: infinite scroll) |

FR names as in W1 (FunctionList):

| FR | W1 name |
| :---- | :---- |
| FR-05-01 | Post a photo to the Social Gallery |
| FR-05-02 | Moderate Social Gallery content |
| FR-05-03 | View the Social Gallery feed |

## 3\. Branches and acceptance tests

Example values (banned keyword, empty feed) are illustrative; replace them with the real moderation rules.

| Branch | Given | When | Then |
| :---- | :---- | :---- | :---- |
| d1 \[stored\] | a visitor has a photo and a caption | the visitor taps Post and the CDN stores the photo | the post is saved with user\_id and timestamp |
| d1 \[upload failed\] | the CDN cannot be reached | the visitor taps Post | an error is shown, no post is created and the visitor is asked to retry or cancel (d5) |
| d5 \[retry\] | the upload error is shown | the visitor chooses retry | the post screen is shown again through merge m1 |
| d5 \[cancel\] | the upload error is shown | the visitor chooses cancel | no post is created and the post flow ends |
| d2 \[not flagged\] | a clean photo and caption | the post is saved | the post is published to the public feed |
| d2 \[flagged\] | a caption with a banned keyword | the post is saved | the post is held hidden and added to the moderation queue; it is never shown first |
| Report path (no decision) | a published post | a visitor reports it | the post is hidden at once and joins the queue before any moderator looks |
| d4 \[violates\] | a queued or reported post | Staff confirm the violation | the post is removed and the author is notified |
| d4 \[no violation\] | a held or reported post that follows the rules | Staff clear it | the post is made public: published if the filter held it, restored if it was reported |
| d3 \[found\] | published posts exist | a visitor opens the Social Gallery tab or scrolls to the next page | the page shows the newest posts first and the photos load from the CDN before the grid is shown |
| d3 \[none, first page\] | no published posts | a visitor opens the tab | a message says the gallery is empty |
| d3 \[none, later page\] | the visitor has already seen all published posts | the visitor scrolls to the end and the next page is queried | a message says there are no more posts; the gallery is not reported as empty |
| d6 \[reached end\] | a page of posts is shown | the visitor scrolls to the end of the page | the next page is queried through merge mp |
| d6 \[stops scrolling\] | a page of posts is shown | the visitor stops scrolling | browsing ends and no more queries are made |

## 4\. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
| :---- | :---- | :---- |
| Post | Published, Hidden pending review, Removed (set in s6, s7, s8, s9, s10) | \[NEEDS CLARIFICATION: add states from other diagrams, if any\] |

## 5\. Screens touched

Filled in Lesson 8 from the Screen List (`screen-list.md`).

| Actor action | Screen ID |
| :---- | :---- |
| Select photo, write caption, tag location and tap Post (v1) | S-F05-01 (M-F05-01 Create Post Sheet) |
| Report a post as violating (v2) | S-F05-01 (M-F05-02 Report Post Dialog) |
| Open Social Gallery tab and scroll to the end of the page (v3, d6) | S-F05-01 |
| Review post, photo and reports in the queue and decide (o1, d4) | S-F06-01 (Admin Dashboard, moderation queue; owner Hiệp) |
| See the upload error and choose retry or cancel (s3, d5), the photo grid (s13), "gallery is empty" (s14) or "no more posts" (s15) | S-F05-01 |

## 6\. Open questions

| \# | Question | Blocking? | Default applied |
| :---- | :---- | :---- | :---- |
| 1 | \[NEEDS CLARIFICATION: FR-05-01 has no failure path for a failed upload. Add an IF clause?\] | No | Error, retry and cancel drawn (s3, d5, m1); traced to FR-05-01. |
| 2 | \[NEEDS CLARIFICATION: FR-05-02 covers hiding a post pending manual review, not removing it, publishing or restoring it, or telling the author (s9, s10).\] | No | Drawn; traced to FR-05-02. |
| 3 | \[NEEDS CLARIFICATION: FR-05-01 and FR-05-03 are Should and FR-05-02 is Must in W1. If only Must is built, a moderation queue exists but no posting.\] | No | All three FRs drawn as written. |
| 4 | \[NEEDS CLARIFICATION: Lane "Staff & Admin" (Context Diagram) vs "moderator" (sequence diagram S-11b). The F-05 lane list given for this task has no staff lane, but moderation needs one.\] | No | "Staff & Admin". |
| 5 | \[NEEDS CLARIFICATION: Does the CDN lane serve photos when browsing (c2)? FR-05-01-INT covers only storing the photo.\] | No | Drawn and traced to FR-05-01 (INT row). |
| 6 | \[NEEDS CLARIFICATION: FR-05-03 gives no empty-feed behaviour (s14) and no end-of-feed behaviour (s15).\] | No | Both messages drawn; traced to FR-05-03. |
| 7 | \[NEEDS CLARIFICATION: The workbook has no business-rule list for F-05 (for example the banned keywords, page size).\] | No | None applied. |
| 8 | \[NEEDS CLARIFICATION: s8 hides a post after one report, so one user can hide anyone's post. Is there a minimum number of reports or a limit per user? If a post already in the queue is reported again, is it a new queue entry or merged?\] | No | One report hides the post at once, as FR-05-02 states; a repeat report is not drawn. |
| 9 | \[NEEDS CLARIFICATION: No FR says what the author or the reporter sees after posting, after a report, after removal (s9) or after a held post is cleared (s10). Which channel is used to notify the author, in-app or push (push needs a Messaging Providers lane)?\] | No | Not drawn. |

## 7\. Verification log

| Check | Result | By | Date |
| :---- | :---- | :---- | :---- |
| Renders on mermaid.live | Parse check passed (Mermaid 11.16.0, mermaid-cli); visual check on mermaid.live pending |  | 2026-12-07 |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass: d1 (2), d2 (2), d3 (3), d4 (2), d5 (2), d6 (2) |  | 2026-12-07 |
| No action has two incoming flows (merge used instead) | Pass: m1, mq and mp are merges; only stop nodes have several incoming flows |  | 2026-12-07 |
| Every fork has a matching join | Pass: no fork used |  | 2026-10-26 |
| Every system action cites an FR | Pass (FR-05-01 to FR-05-03 from W1) |  | 2026-10-26 |
| Every FR of this use case appears in the diagram | Pass (3 of 3\) |  | 2026-10-26 |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Open: see section 6 \#4 |  | 2026-10-26 |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Partly: S-11a, S-11b, S-11c use the same lanes; FR IDs to be added to the sequence diagrams |  | 2026-10-26 |
| AI critic prompt run, findings resolved or logged as open questions | Run by the same AI that drafted the diagram; findings logged as section 6 \#1 to \#3, \#5 and \#8 to \#9. Peer team to repeat independently |  | 2026-12-07 |

&nbsp;

