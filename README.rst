=============
socketmap-sql
=============

A socketmap_ script for interfacing with an SQL database.

.. _socketmap: http://www.postfix.org/socketmap_table.5.html

Why?
====

I have a number of FreeBSD_ servers, with one intended to act as my primary
mailserver (the current one and remaining one becoming secondary mailservers).
The problem is that I'm using Postfix_, and trying very hard to stick to
precompiled packages rather than using ports, and Postfix on FreeBSD lacks
bindings to databases. In my case, I wanted to be able to use an SQL database.

.. _FreeBSD: https://www.freebsd.org/
.. _Postfix: http://www.postfix.org/

Configuration format
====================

Configuration files are INI files containing three types of section.

First is the ``[database]`` section, which gives database connection details.
The *driver* field specifies the driver to use; if omitted, its value defaults
to *sqlite3*. The remaining fields are passed to the driver's ``connect()``
function.

::

    [database]
    driver = sqlite3
    database = /path/to/sqlite.db

The ``[misc]`` section is required, even if left empty. Set
``recipient_delimiter`` here to strip a suffix from the local part of an
address when using the *local* or *split* transform.

Other sections start with ``table:``, and denote virtual tables to be queried.
There are two fields: *transform* (optional) and *query* (required).

The *transform* field gives the name of a transformation to apply to the query
parameter before its use in the query. The default is to accept the
parameter as-is (*all*). Other values can be a reference to a Python function
in the form 'module:function', *local* for just the local part, *domain* for
the domain part of the address, and *split* breaks an email address in two.
It must return a list or tuple giving the positional arguments to use in the
query.

The *query* field gives an SQL query to be used to generate the synthetic table.
Use placeholders as specified by the database driver's documentation.

Usage
=====

Run with::

    socketmap-sql --config /path/to/config.ini

If you don't provide the *--config* flag, it defaults to
``/etc/socketmap-sql.ini``.

Try a lookup with SQLite
========================

With ``socketmap-sql`` installed, run these commands in an empty directory.
Python 3.12 or later includes the SQLite command line used here. You don't
need a running mail server.

.. code-block:: sh

    python3 -m sqlite3 aliases.db "CREATE TABLE aliases (local_part TEXT, domain TEXT, target TEXT, PRIMARY KEY (local_part, domain))"
    python3 -m sqlite3 aliases.db "INSERT INTO aliases VALUES ('sales', 'example.org', 'team@example.net')"

Save the following as ``example.ini`` in the same directory. The relative
database path is resolved from the directory where you start the program.

.. code-block:: ini

    [database]
    database = aliases.db

    [misc]
    recipient_delimiter = +

    [table:aliases]
    transform = split
    query = SELECT target FROM aliases WHERE local_part = ? AND domain = ?

Start the debug client with a longer idle timeout to allow time to type::

    $ socketmap-sql --config example.ini --client --timeout 120
    Type '.exit' to exit.
    socketmap> aliases Sales+web@Example.org
    OK team@example.net
    socketmap> aliases nobody@example.org
    NOTFOUND
    socketmap> .exit

Enter the table name (without ``table:``), a space and the lookup key.
For the first request, *split* binds ``sales`` and ``example.org`` to the two
placeholders in that order. A match returns the first column of the first
row. The second query finds no row.

Without ``--client``, the program expects netstrings. For example, this sends
the same first request, with the length of its 29-byte payload and no newline::

    $ printf '29:aliases Sales+web@Example.org,' | socketmap-sql --config example.ini
    19:OK team@example.net,

Postfix
=======

This script is intended to be executed by Postfix's spawn_ mechanism, meaning
it reads its input and writes its output to stdin and stdout respectively.

.. _spawn: http://www.postfix.org/spawn.8.html

Assuming you've installed the script in ``/usr/local/libexec``, add the
following to ``master.cf``::

    sockmapd  unix  -      -       n       -       1       spawn
      user=nobody argv=/usr/local/libexec/socketmap-sql

Compatibility
=============

The script only supports Python 3.12+. It may work with earlier versions, but
I can't give any guarantees of that.

.. vim:set ft=rst:
