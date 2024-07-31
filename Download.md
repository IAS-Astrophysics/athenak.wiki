If you are reading this documentation, the easiest way to download AthenaK is to clone it directly from the [Repository](https://github.com/IAS-Astrophysics/athenak) page.

Else, you can download from the command line using any git client. Let the target directory for the code be denoted by `${athena}`.  Then clone with:

    $ git clone --recursive \
      https://TOKEN_NAME:TOKEN@github.com/IAS-Astrophysics/athenak.git ${athena}

where `TOKEN_NAME` and `TOKEN` are [personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) required with two-factor authentication on GitHub.

The `--recursive` option clones the Kokkos repository along with AthenaK.  If you clone the code without Kokkos, you must get Kokkos manually in the top-level directory containing the code:

    $ git clone https://TOKEN_NAME:TOKEN@github.com/IAS-Astrophysics/athenak.git $athena
    $ cd ${athena}
    $ git submodule init
    $ git submodule update