For more about molecule, read the [molecule
docs](https://molecule.readthedocs.io/en/latest/index.html).

As you write your playbook, you can apply it in order to test it locally.

    $ molecule converge

You can pass arguments to ansible-playbook in order to pickup at a specific
step.

    $ molecule converge -- --start-at-task='datagov-deploy-solr : copy solr schema file'

You can log into the machine to inspect it, too.

    $ molecule login

If you're working with multiple hosts, pass the `-h` option.

    $ molecule login -h bionic

If you're working with multiple scenarios, just pass the `-s` option.

    $ molecule converge -s python

Once the playbook completes successfully with `converge`, you can run the tests against it.

    $ molecule verify

Once you're all done, you want to start from scratch. Running `test` will destroy the test container and run everything from a clean state.

    $ molecule --debug test

--

For ansible roles that are still using test-kitchen, like project-open-data-dashboard

* install ansible: `pip3 install --user ansible`
* update `$PATH`
* from root of the `datagov-deploy` repo run `make test-kitchen-dashboard-web`

To test from the CI/staging env:

```
ssh -l username jump.ci.datagov.us
sudo su -l ubuntu
cd datagov-deploy
pipenv shell
ansible -m ping all
# Or
cd ansible
ansible-playbook dashboard-web.yml --tags deploy
```