# conda-notes

This repository contains various tips, tricks, and solutions related to managing environments and packages with Conda.

## Disable SSL Verification (Temporary Fix)

If you're encountering issues related to SSL verification while using Conda, you can temporarily disable SSL verification as a workaround. This may help resolve issues like certificate errors during package installations.

### Steps to Disable SSL Verification

1. Disable SSL verification by running the following command:

    ```bash
    conda config --set ssl_verify false
    ```

2. Retry your installation command:

    ```bash
    conda install cudatoolkit
    ```

3. **Re-enable SSL verification** after the installation is complete to restore security:

    ```bash
    conda config --set ssl_verify true
    ```

> **Warning**: Disabling SSL verification is **not** recommended for long-term use, as it introduces security risks by bypassing certificate checks. Use this solution only as a temporary fix. Be sure to re-enable SSL verification immediately after the installation.
