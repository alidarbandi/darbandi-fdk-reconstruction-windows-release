# Windows Portable User Manual

## 1. What This Release Contains

The Windows portable release contains:

- `Darbandi FDK Reconstruction.exe`
- a bundled Python runtime
- GUI dependencies
- NumPy, SciPy, pandas, tifffile, Matplotlib, OpenCV, and scikit-image
- TIGRE package files and CUDA runtime DLLs from the build environment
- the project README and user manual

The user does not need to install Python or any Python packages.

## 2. Download And Run

1. Go to the latest GitHub Release.
2. Download `Darbandi_FDK_Reconstruction_Windows_Portable.zip`.
3. Right-click the zip and choose **Extract All**.
4. Open the extracted folder named `Darbandi FDK Reconstruction`.
5. Double-click `Darbandi FDK Reconstruction.exe`.

Do not run the executable directly from inside the zip viewer. Extract the zip first.

## 3. Moving To Another Computer

Copy the full extracted `Darbandi FDK Reconstruction` folder to the other computer. The executable depends on the included `_internal` folder, so keep the folder structure unchanged.

Recommended transfer methods:

- USB drive
- network drive
- cloud storage
- downloading the zip directly from GitHub Releases

## 4. Hardware Requirement

The app can open and display the GUI without Python installed. For TIGRE FDK reconstruction, the target computer must have:

- Windows 10 or Windows 11, 64-bit
- an NVIDIA GPU supported by TIGRE/CUDA
- a compatible NVIDIA display/GPU driver
- enough RAM and GPU memory for the selected tomogram size

The portable release includes Python packages, but it does not replace the NVIDIA GPU driver.

## 5. Basic Workflow

1. Select the projection folder.
2. Select the reference/flat-field folder.
3. Select the metadata CSV.
4. Select an output folder.
5. Confirm filename, angle, and optional shift columns.
6. Enter geometry values such as DSO, DSD, voxel size, detector rows, detector columns, and reconstruction dimensions.
7. Use preprocessing and shift correction options.
8. Optionally run center-offset search.
9. Run TIGRE FDK reconstruction.
10. Save the reconstruction and logs.

## 6. Default Settings

The release uses the optimized defaults from the project:

- invert angle sign for TIGRE enabled
- remove duplicate endpoint angle enabled
- clip transmission enabled
- set negative attenuation to zero enabled
- pre-log projection shift correction enabled
- shift mode preset `Mode A`
- x and y shift signs set to `+1`
- shift values interpreted as correction values

## 7. Troubleshooting

If the app does not open:

- extract the zip before running
- keep `_internal` next to the executable
- avoid running from a protected folder
- try a short path such as `C:\DarbandiFDK`

If TIGRE reconstruction fails:

- update the NVIDIA GPU driver
- reduce reconstruction size
- reduce preview search count
- use single-slice preview mode
- close other GPU-heavy applications

If Windows warns about an unknown publisher:

- choose **More info**
- choose **Run anyway**

The executable is not code-signed.

## 8. Build Validation

This release was validated on the build machine by:

- launching the packaged GUI
- checking the packaged executable help command
- running a packaged diagnostic self-test
- confirming TIGRE import succeeded from the packaged executable

