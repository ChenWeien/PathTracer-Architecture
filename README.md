# Path Tracer Architecture

The top-level RLDonut flow stays the same. The four changes strengthen texture retirement, offscreen frame fencing, and binding-set refresh when resources change.

## Before the changes

```mermaid
flowchart TB
  subgraph host["Reallusion host - D3D11"]
    substance["Substance textures"]
    video["Video textures"]
    rlScene["RL scene and materials"]
  end

  subgraph rtx["RLVenusRender / RLDonut / RTXPT"]
    sample["Sample<br/>owns bridges and drives updates"]
    importer["VenusImporter<br/>maps RL materials to Donut materials"]
    subBridge["Substance D3D12 bridge"]
    videoBridge["Video D3D12 bridge"]
    slots["Transfer slots<br/>native sharing attempt or CPU fallback"]
    outputs["Bridge output textures"]
    materials["Donut scene materials"]
    binding["MaterialBindingCache<br/>cached by material pointer"]
    render["RTX render passes"]
    textureCache["TextureCache<br/>queues texture retirement"]
  end

  substance --> subBridge
  video --> videoBridge
  sample --> subBridge
  sample --> videoBridge
  sample -->|"injects bridge references"| importer
  rlScene --> importer
  importer -->|"UpdateMaterial"| subBridge
  importer -->|"UpdateMaterial"| videoBridge
  subBridge --> slots
  videoBridge --> slots
  slots --> outputs --> materials --> binding --> render
  outputs -.->|"queued retirement"| textureCache

  removed["Material removed"] --> cleanup["Importer removal callback"]
  cleanup --> textureCache
  cleanup -.->|"no RemoveMaterial call"| retained["Bridge groups and source entries can remain"]
  resize["Source texture resized"] --> replace["Replace slot pair directly"] --> slots

  subgraph frame["Frame and export"]
    export["Offscreen export"]
    manager["DeviceManager"]
    swap["SwapChainDX12"]
    dxgi["DXGI Present and frame fence"]
    missing["Hidden-window early return<br/>frame fence not signaled"]
  end
  export --> manager
  manager -->|"visible"| swap --> dxgi
  manager -.->|"hidden"| missing
```

## After the changes

```mermaid
flowchart TB
  subgraph host["Reallusion host - D3D11"]
    substance["Substance textures"]
    video["Video textures"]
    rlScene["RL scene and materials"]
  end

  subgraph rtx["RLVenusRender / RLDonut / RTXPT"]
    sample["Sample<br/>owns bridges and drives updates"]
    importer["VenusImporter<br/>maps RL materials to Donut materials"]
    subBridge["Substance D3D12 bridge"]
    videoBridge["Video D3D12 bridge"]
    slots["Shared DX11/DX12 transfer slots<br/>explicit interop allocation and graphics queue"]
    outputs["Bridge output textures"]
    materials["Donut scene materials"]
    binding["MaterialBindingCache<br/>rebuilds when descriptors change"]
    render["RTX render passes"]
    textureCache["TextureCache<br/>queues output retirement"]
    retirement["D3D12SharedTextureRetirement"]
    safeRelease["Release slots after both queues finish"]
  end

  substance --> subBridge
  video --> videoBridge
  sample --> subBridge
  sample --> videoBridge
  sample -->|"injects bridge references"| importer
  rlScene --> importer
  importer -->|"UpdateMaterial"| subBridge
  importer -->|"UpdateMaterial"| videoBridge
  subBridge --> slots
  videoBridge --> slots
  slots --> outputs --> materials --> binding --> render
  outputs -.->|"queued retirement"| textureCache

  removed["Material removed"] --> importer
  importer -->|"RemoveMaterial"| subBridge
  importer -->|"RemoveMaterial"| videoBridge
  subBridge -->|"prune groups and sources"| retirement
  videoBridge -->|"prune groups and sources"| retirement
  slots -->|"replaced slots"| retirement
  retirement -->|"D3D11 producer and D3D12 consumer complete"| safeRelease
  subBridge -.->|"retire output textures"| textureCache
  videoBridge -.->|"retire output textures"| textureCache

  subgraph frame["Frame and export"]
    export["Offscreen export"]
    manager["DeviceManager"]
    swap["SwapChainDX12<br/>receives present-image flag"]
    dxgi["DXGI Present<br/>only when requested and visible"]
    fence["Graphics queue signals frame fence"]
  end
  export --> manager --> swap
  swap -.->|"optional image present"| dxgi
  swap -->|"also when presentation is skipped"| fence
```