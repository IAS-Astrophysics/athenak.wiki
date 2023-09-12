If you are reading this documentation, the easiest way to download the code is to clone it directly from the [Repository](https://gitlab.com/theias/hpc/jmstone/athena-parthenon/athenak) page.

Else, you can download the code from the command line using any git client. Let the target directory for the code be denoted by `${athena}`.  Then clone the code with:

    $ git clone --recursive \
      https://TOKEN_NAME:TOKEN@gitlab.com/theias/hpc/jmstone/athena-parthenon/athenak.git ${athena}

where `TOKEN_NAME` and `TOKEN` are [personal access tokens](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) required with two-factor authentication on GitLab.

The `--recursive` option clones the Kokkos repository along with AthenaK.  If you clone the code without `Kokkos`, you must get `Kokkos` manually in the top-level directory containing the code:

    $ git clone https://TOKEN_NAME:TOKEN@gitlab.com/theias/hpc/jmstone/athena-parthenon/athenak.git $athena
    $ cd ${athena}
    $ git submodule init
    $ git submodule update