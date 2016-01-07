# Build release archive (Linux OS required):
0. **Packaging script only handles following items, for now: DB*.bnk files, Manifests, Bnk1.map**
1. Copy other resources to directory workspace/build/private/2.00A, taking TDU directory hierarchy into account.
2. Launch packaging script:

     cd scripts/build
     ./package.sh 

# Deploy to TDU install
Extract zip file to TDU install directory.