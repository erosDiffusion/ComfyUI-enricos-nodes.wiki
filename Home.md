# Welcome to **the Compositor Wiki**!

If a picture is worth a thousand words. Just compose the perfect one and save you the typing!

In this wiki you will find:
- tips & tricks 
- workflows
- video guides on how to use the Compositor effectively.
 
To ask for feature or showcase best results..
- head over to the [discussions](https://github.com/erosDiffusion/ComfyUI-enricos-nodes/discussions)



![v3_at_the_beach_2](https://github.com/user-attachments/assets/02d306ab-ce99-4b75-80fa-54e48b683e96)
![ComfyUI_temp_yzxpa_00020_](https://github.com/user-attachments/assets/ad7c443c-41d5-4c1a-b8ce-4d17ebf1da4c)

## Sample Use Cases

### Magazine Workflow
[v3.1 Magazine cover - workflow download](https://github.com/user-attachments/files/17116104/magazine.cover.flow.-.2.json)
In this workflow there is an advanced usage of the Compositor.  
Infact we have two compositors!.
First we run a compositior against an open pose. We set the scene render and with some luck we find a scene we like.
We also use ip adapter to influence the content and dress with something we like.
Then, as we want to composite some graphics or other elements on top we do some masking and lay out our model on top of our logo and background in another compositor. You might need to use the tools to align stuff (the tool is experimental so when you move out if the selection disappears - we do when saving - just re-select and center. sometimes it does not center but...
Additionally we put some other elements like other logos We do another run of low denoising to blend items together.

the quality of the final image depends on many factors...this is just an example.


![ComfyUI_01807_](https://github.com/user-attachments/assets/a741919c-d5d7-4046-93c4-4da4298f22c3)

the workflow (use the link above to download)
![v3 1-magazine-2](https://github.com/user-attachments/assets/3a1e8ee2-e5eb-4d8f-a7db-f81165c4a30d)

### Aviator Loop issues
like an aviator flying his plane, compositor can go in a loop (and it's not what you want). But... why ?  
This workflow explains it: run it then just change the seed from global to use a random one.  
hint: the workflow stops the flow on config change, when you continue by re-enqueuing, due to seed change, comfy will see it as it needs to re-render what's changed (which is all that's on the left of compositor!) and you have your loop as compositor will stop and then re-enqueues... to avoid it. use fixed values on the left or change them only when needed.

[v3.1 aviator loop issue - worfklow download](https://github.com/user-attachments/files/17116793/v3.1-0.0.1.aviator.loop.issue.json)
![image](https://github.com/user-attachments/assets/aaaf75fd-bb53-4dfe-bca3-854523edaa23)


![v3 1 loop issue - workflow download](https://github.com/user-attachments/assets/b5d16298-91b3-44ec-8b68-bae53470a106)



## Other Media/Internet Coverage

If you covered my node, did demo, workflow or just discussed it: let me know!
I will add links here!:

- https://www.youtube.com/watch?v=bKh-oqMMFZI 
- https://www.reddit.com/r/comfyui/comments/1flr0z0/blend_8_images_into_one_with_perfect_lighting/
- https://www.pudn.com/Download/item/id/1724448520716518.html
