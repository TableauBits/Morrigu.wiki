There are a few bugs that I'm aware of, and this is where I'll be listing them:

## Vulkan specific bugs:
- ~~ImGui causes validation error when dragging an ImGui window out of the main application window (Docking feature).~~ **Turns out this was an ImGui bug, and was fixed by updating the dependency ([#44](https://github.com/Ithyx/Morrigu/pull/44)).**
- ~~Multiple scenes won't work with vulkan, due to how we handle cameras.~~ **Fixed in [#45](https://github.com/Ithyx/Morrigu/pull/45).**

## General bugs:
- Transparency is not handled very well for draw call ordering at the moment. I have yet to decide if this is an actual bug or a **design choice™**
- Rotation is quite buggy, although the effects are more visible in vulkan. This is probably because of imprecisions coming from using glm::rotate and glm::radians. I hope this goes away when moving to quaternions-based rotation.